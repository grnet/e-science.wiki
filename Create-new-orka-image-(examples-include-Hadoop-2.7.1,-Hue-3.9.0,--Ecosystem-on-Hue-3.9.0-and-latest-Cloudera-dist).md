# Instructions for the creation of hadoop images for orka application.

Instructions include creation of images from Apache distributions (Base Hadoop+Flume, Base Hadoop+Flume+Hue, Enriched Hadoop Ecosystem) and also using the latest cloudera distribution.

## Hadoop Base image (General instructions and example for Hadoop-2.7.1)

Every instruction regarding image creation is executed as root.

### Set up Debian 8.0 repositories and update/upgrade
Create VM in ~okeanos with Debian 8.0 image.
If needed change mirrors in /etc/apt/sources.list, I changed it to:

    deb http://ftp.gr.debian.org/debian/ jessie main
    deb-src http://ftp.gr.debian.org/debian/ jessie main

    deb http://security.debian.org/ jessie/updates main
    deb-src http://security.debian.org/ jessie/updates main

    # jessie-updates, previously known as 'volatile'
    deb http://ftp.gr.debian.org/debian/ jessie-updates main
    deb-src http://ftp.gr.debian.org/debian/ jessie-updates main

and then

    apt-get update
    apt-get upgrade
    apt-get install sudo

### Installing the snf-image creator.

    nano /etc/apt/sources.list
Add line: deb http://apt.dev.grnet.gr jessie/

    apt-get install curl
    curl https://dev.grnet.gr/files/apt-grnetdev.pub | apt-key add -
    apt-get update
    apt-get install snf-image-creator
    if asked for “supermin appliance”, choose “Yes”
    apt-get install python-pip
    pip install kamaki==0.13.4
    
### Installing Oracle Java
    echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu precise main" | tee /etc/apt/sources.list.d/webupd8team-java.list
    
    echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu precise main" | tee -a /etc/apt/sources.list.d/webupd8team-java.list
    
    apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886
    apt-get update
    apt-get install oracle-java8-installer
    apt-get install oracle-java8-set-default


### Disable ipv6
nano /etc/sysctl.conf and add following lines:

    net.ipv6.conf.all.disable_ipv6 = 1
    net.ipv6.conf.default.disable_ipv6 = 1
    net.ipv6.conf.lo.disable_ipv6 = 1

### Configuring ssh parameters
nano /etc/ssh/ssh_config and uncomment/add the following lines:

    StrictHostKeyChecking no
    UserKnownHostsFile=/dev/null

### Removing potentially problematic line from /etc/hosts
nano /etc/hosts file and remove second line (e.g 127.0.1.1  snf-675614). We do this because VM's hostname will be used with the private ip assigned to it by ~okeanos for the Hadoop cluster.
    

### Download Hadoop installation files
    cd /usr/local
    wget http://apache.forthnet.gr/hadoop/common/stable/hadoop-2.7.1.tar.gz


### Unzip Hadoop files to /usr/local directory

    tar xvzf /usr/local/hadoop-2.7.1.tar.gz


### Installing Flume

    wget https://www.apache.org/dist/flume/stable/apache-flume-1.6.0-bin.tar.gz

### Unpack to installation directory

    tar xvzf apache-flume-1.6.0-bin.tar.gz
    mv apache-flume-1.6.0-bin /usr/local/flume


### Setup Flume environment

    cp $FLUME_CONF_DIR/flume-env.sh.template $FLUME_CONF_DIR/flume-env.sh
    echo export JAVA_HOME=$JAVA_HOME >> $FLUME_CONF_DIR/flume-env.sh
    echo export JAVA_OPTS=\"-Xms500m -Xmx2000m\" >> $FLUME_CONF_DIR/flume-env.sh
    mkdir -p $FLUME_HOME/plugins.d

### Daemonize flume-agent

    mkdir -p /var/log/flume
    mkdir -p /var/run/flume



## Image creation
For image creation, following command must be executed:

    snf-mkimage --public --print-syspreps -f -u image_name -t {{token}} -a {{authentication url}} -r image_name /


### Getting the pithos uuid of a newly created image

    kamaki image list | grep <new image name>

e.g for Hadoop-2.7.1

    kamaki image list | grep Hadoop-2.7.1

will return

    f73644bb-b51c-4a27-90c7-9a4374ffe362 Hadoop-2.7.1


## Additions in code and database (Production VM/Staging VM/Database VM)
After the image is created, uploaded on pithos and registered in kamaki, two additional actions are needed for the image to be  usable. 

### Insert into orka_images in database (Staging VM or Database VM for Production)

Insert the newly created image in the database. File <project_root>/deploy/roles/webserver/files/backend_insert_tables.sql can be checked for examples of how a new image (Orka or VRE) is added.

For the Hadoop-2.7.1 image we did the following:

    sudo -u postgres psql
    \c escience;
    INSERT INTO backend_orkaimage VALUES (6, 'Hadoop-2.7.1','f73644bb-b51c-4a27-90c7-9a4374ffe362', '{"Debian":{"version":"8.0","help":"https://www.debian.org/"},"Hadoop":{"version":"2.7.1","help":"https://hadoop.apache.org/"},"Flume":{"version":"1.6","help":"https://flume.apache.org/"}}');
    \q

### Implementation in backend code (Staging or Production VM)
In webapp/backend/cluster_errors_constants.py file add the following line inside pithos_images_uuids_properties dictionary

    "f73644bb-b51c-4a27-90c7-9a4374ffe362": {"role":"yarn", "tags":"-t postconfig", "image":"hadoopbase"}

Rebuild project

    cd <project_root>
    . prod_rebuild.sh




## Hue 3.9.0 image creation on top of Hadoop-2.7.1

Create ~okeanos VM with Hadoop-2.7.1 image.

### Installing Hue Dependencies

    apt-get update
    apt-get install -y ant
    apt-get install -y gcc g++
    apt-get install -y libkrb5-dev libmysqlclient-dev
    apt-get install -y libssl-dev libsasl2-dev libsasl2-modules-gssapi-mit
    apt-get install -y libsqlite3-dev
    apt-get install -y libtidy-0.99-0 libxml2-dev libxslt-dev
    apt-get install -y maven
    apt-get install -y libldap2-dev libgmp3-dev
    apt-get install -y python-dev python-simplejson python-setuptools
    apt-get install postgresql-9.4 postgresql-client-9.4

### Download Hue tar

    wget https://dl.dropboxusercontent.com/u/730827/hue/releases/3.9.0/hue-3.9.0.tgz

### Installing Hue

    tar -xvzf hue-3.9.0.tgz
    cd hue-3.9.0
    make install

Hue-3.9.0 is now installed on /usr/local/hue. Image now can be created in the same way described before:

    snf-mkimage --public --print-syspreps -f -u Hue-3.9.0 -t {{token}} -a {{authentication url}} -r Hue-3.9.0 /


### Insert Hue into orka_images in database (Staging VM or Database VM for Production)

For the Hue-3.9.0 image:

    sudo -u postgres psql
    \c escience;
    INSERT INTO backend_orkaimage VALUES (7, 'Hue-3.9.0', 'b403262a-48d3-49f3-ac85-a0570af7ebf9', '{"Debian":{"version":"8.2","help":"https://www.debian.org/"},"Hadoop":{"version":"2.7.1","help":"https://hadoop.apache.org/"},"Flume":{"version":"1.6","help":"https://flume.apache.org/"},"Hue":{"version":"3.9.0","help":"http://gethue.com/"}}');
    \q

### Implementation of Hue in backend code (Staging or Production VM)
In webapp/backend/cluster_errors_constants.py file add the following line inside pithos_images_uuids_properties dictionary

    "b403262a-48d3-49f3-ac85-a0570af7ebf9": {"role":"yarn", "tags":"-t postconfig,hueconfig", "image":"hue"},

Rebuild project

    cd <project_root>
    . prod_rebuild.sh




## Ecosystem image creation on top of Hue-3.9.0

Create ~okeanos VM with Hue-3.9.0 image.

### Install Pig

    wget http://mirrors.myaegean.gr/apache/pig/latest/pig-0.15.0.tar.gz
    tar -zxvf pig-0.15.0.tar.gz
    mv pig-0.15.0/ /usr/local/pig

### Install Oozie
    
    apt-get install zip
    wget http://mirrors.myaegean.gr/apache/oozie/4.1.0/oozie-4.1.0.tar.gz
    tar -xvzf oozie-4.1.0.tar.gz
    cd oozie-4.1.0
    mvn clean package assembly:single -P hadoop-2 -DskipTests

    mkdir Oozie
    cp -R distro/target/oozie-4.1.0-distro/oozie-4.1.0/ Oozie/
    cd Oozie/oozie-4.1.0
    mkdir libext
    cp -R ../../hadooplibs/hadoop-2/target/hadooplibs/hadooplib-2.3.0.oozie-4.1.0/* libext/
    cd libext/
    wget http://dev.sencha.com/deploy/ext-2.2.zip
    cd ../../
    mv oozie-4.1.0/ /usr/local/oozie
    cd /usr/local/oozie/bin
    ./oozie-setup.sh prepare-war


### Install Hbase

    wget http://apache.tsl.gr/hbase/stable/hbase-1.1.2-bin.tar.gz
    tar -xvzf hbase-1.1.2-bin.tar.gz
    mv hbase-1.1.2/ /usr/local/hbase

### Install Spark

    wget http://apache.forthnet.gr/spark/spark-1.5.0/spark-1.5.0-bin-hadoop2.6.tgz
    tar xvzf spark-1.5.0-bin-hadoop2.6.tgz
    mv spark-1.5.0-bin-hadoop2.6/ /usr/local/spark


### Install Sbt
    echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list
    apt-get install apt-transport-https
    apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 642AC823
    apt-get update
    apt-get install sbt 

### Install Spark Job server

    cd /usr/local/spark
    git clone https://github.com/spark-jobserver/spark-jobserver.git

### Install Hive

    apt-get install subversion
    cd  /usr/local/
    svn co http://svn.apache.org/repos/asf/hive/trunk hive
    mvn clean package install -DskipTests -Phadoop-2,dist
    cd conf/
    cp hive-env.sh.template hive-env.sh
nano hive-env.sh and add following lines:

    export HIVE_CONF_DIR=$HIVE_HOME/conf
    export HIVE_AUX_JARS_PATH=$HIVE_HOME/lib
    export HADOOP_HOME=/usr/local/hadoop
    cd packaging/target/apache-hive-1.2.0-SNAPSHOT-bin/apache-hive-1.2.0-SNAPSHOT-bin/lib
    
    cp -r * /usr/local/hive/lib/
    apt-get install libpostgresql-jdbc-java
    ln -s /usr/share/java/postgresql-jdbc4.jar /usr/local/hive/lib/postgresql-jdbc4.jar


## Create Ecosystem-on-Hue-3.9.0

    snf-mkimage --public --print-syspreps -f -u Ecosystem-on-Hue-3.9.0 -t {{token}} -a {{authentication url}} -r Ecosystem-on-Hue-3.9.0 /


### Insert Hadoop Ecosystem image into orka_images in database (Staging VM or Database VM for Production)

    sudo -u postgres psql
    \c escience;
    INSERT INTO backend_orkaimage VALUES (8, 'Ecosystem-on-Hue-3.9.0', 'd82409c1-5db0-49a3-b0da-81ebfaea1012', '{"Debian":{"version":"8.2","help":"https://www.debian.org/"},"Hadoop":{"version":"2.7.1","help":"https://hadoop.apache.org/"},"Flume":{"version":"1.6","help":"https://flume.apache.org/"},"Hue":{"version":"3.9.0","help":"http://gethue.com/"},"Pig":{"version":"0.15.0","help":"http://pig.apache.org/"},"Hive":{"version":"1.2.0","help":"http://hive.apache.org/"},"Hbase":{"version":"1.1.2","help":"http://hbase.apache.org/"},"Oozie":{"version":"4.1.0","help":"http://oozie.apache.org/"},"Spark":{"version":"1.5.0","help":"http://spark.apache.org/"}}');
    \q

### Implementation of Ecosystem in backend code (Staging or Production VM)
In webapp/backend/cluster_errors_constants.py file add the following line inside pithos_images_uuids_properties dictionary

    "d82409c1-5db0-49a3-b0da-81ebfaea1012": {"role":"yarn", "tags":"-t postconfig,hueconfig,ecoconfig", "image":"ecosystem"},

Rebuild project

    cd <project_root>
    . prod_rebuild.sh

## Cloudera image (General instructions and example for Cloudera-CDH-5.4.7)

Every instruction regarding image creation is executed as root.

### Set up Debian 7.8 repositories and update/upgrade
Create VM in ~okeanos with Debian 7.8 image.
If needed change mirrors in /etc/apt/sources.list, I changed it to:

    deb http://ftp.gr.debian.org/debian wheezy main
    deb-src http://ftp.gr.debian.org/debian wheezy main

    deb http://security.debian.org/ wheezy/updates main
    deb-src http://security.debian.org/ wheezy/updates main

    # wheezy-updates, previously known as 'volatile'
    deb http://ftp.debian.org/debian/ wheezy-updates main
    deb-src http://ftp.debian.org/debian/ wheezy-updates main

and then

    apt-get update
    apt-get upgrade
    apt-get install sudo

### Installing the snf-image creator.

    apt-get install curl
    curl https://dev.grnet.gr/files/apt-grnetdev.pub | apt-key add -

nano /etc/apt/sources.list and add line :

        deb http://apt.dev.grnet.gr wheezy/
then:

    apt-get update
    apt-get install snf-image-creator
if asked for “supermin appliance”, choose “Yes”

    apt-get install python-pip
    pip install kamaki==0.13.4

### Installing Oracle Java and set JAVA environment parameters
    echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu precise main" | tee /etc/apt/sources.list.d/webupd8team-java.list
    echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu precise main" | tee -a /etc/apt/sources.list.d/webupd8team-java.list
    apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886
    apt-get update
    apt-get install oracle-java8-installer
    apt-get install oracle-java8-set-default
    update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/java-8-oracle/bin/java" 1
    update-alternatives --config java
    
### Installing Postgres:
    apt-get install postgresql postgresql-client
    
### Download CDH 5 "1-click Install" package    
    cd ~
    wget http://archive.cloudera.com/cdh5/one-click-install/wheezy/amd64/cdh5-repository_1.0_all.deb
    
### Install the package
    dpkg -i cdh5-repository_1.0_all.deb

### Optionally Add a Repository Key
    wget http://archive.cloudera.com/cdh5/debian/wheezy/amd64/cdh/archive.key -O archive.key
    apt-key add archive.key

### Install Cloudera latest distribution with YARN:

    apt-get update; apt-get install hadoop-yarn-resourcemanager
    apt-get install hadoop-hdfs-namenode
    apt-get install hadoop-hdfs-secondarynamenode
    apt-get install hadoop-yarn-nodemanager hadoop-hdfs-datanode hadoop-mapreduce
    apt-get install hadoop-mapreduce-historyserver hadoop-yarn-proxyserver
    apt-get install hadoop-client

### Install other components:

#### Pig installation
    apt-get install pig

#### Hue installation
    apt-get install hue
    
##### Configuring the Hue Server to Store Data in PostgreSQL
[Configuring and using PostgreSQL for Hue Server](http://www.cloudera.com/content/cloudera/en/documentation/core/latest/topics/cm_mc_hue_service.html#cmig_topic_15_2_unique_1)

#### Oozie installation
    apt-get install oozie
    apt-get install oozie-client

#### Database (Postgresql) configurations for oozie:
    su - postgres
    psql
    CREATE ROLE oozie LOGIN ENCRYPTED PASSWORD 'oozie' NOSUPERUSER INHERIT CREATEDB NOCREATEROLE;
    CREATE DATABASE "oozie" WITH OWNER = oozie ENCODING = 'UTF8' TABLESPACE = pg_default CONNECTION LIMIT = -1;
    \q
    
#### Edit "/etc/postgresql/9.1/main/postgresql.conf"
    listen_addresses property to '*'
    standard_conforming_strings property is set to off  
    
#### Edit "/etc/postgresql/9.1/main/pg_hba.conf"
    # IPv4 local connections:
    host    oozie             oozie             0.0.0.0/0            md5    
    
#### Restart to reload the PostgreSQL configuration 
    /etc/init.d/postgresql restart
    
#### Enabling the Oozie Web Console
    wget http://archive.cloudera.com/gplextras/misc/ext-2.2.zip 
    apt-get install unzip
    unzip ext-2.2.zip -d /var/lib/oozie

#### Spark installation
    apt-get install spark-core spark-master spark-worker spark-history-server spark-python

#### Hive installation
    apt-get install hive hive-metastore hive-server2 hive-hbase

#### To install the PostgreSQL JDBC Driver on a Debian/Ubuntu system:
    apt-get install libpostgresql-jdbc-java
    ln -s /usr/share/java/postgresql-jdbc4.jar /usr/lib/hive/lib/postgresql-jdbc4.jar 

#### Create the metastore database and user account:
    sudo -u postgres psql
    postgres=# CREATE USER hiveuser WITH PASSWORD hiveuser;
    postgres=# CREATE DATABASE metastore;
    postgres=# \c metastore;
    You are now connected to database 'metastore'.
    metastore=# \i /usr/lib/hive/scripts/metastore/upgrade/postgres/hive-schema-0.12.0.postgres.sql
    SET
    SET
    ...
    
#### Grant permission for all metastore tables to user hiveuser:
    sudo -u postgres psql
    \c metastore
    metastore=# \pset tuples_only on
    metastore=# \o /tmp/grant-privs
    metastore=#   SELECT 'GRANT SELECT,INSERT,UPDATE,DELETE ON "'  || schemaname || '". "' ||tablename ||'" TO hiveuser ;'
    metastore-#   FROM pg_tables
    metastore-#   WHERE tableowner = CURRENT_USER and schemaname = 'public';
    metastore=# \o
    metastore=# \pset tuples_only off
    metastore=# \i /tmp/grant-privs

#### Installation for HBase, HBase Master, HBase Thrift Server, HBase REST 
    apt-get install hbase
    apt-get install hbase-master
    apt-get install hbase-thrift
    apt-get install hbase-rest
    apt-get install hbase-regionserver
    
#### Flume installation
    apt-get install flume-ng flume-ng-agent flume-ng-doc
    
Crete a temp directory to host data that will be streamed to hdfs

    mkdir /usr/lib/flume-ng/tmp

### Removing services from start-up
    update-rc.d -f <service> remove

where service:

    flume-ng-agent, hive-metastore, hadoop-hdfs-datanode, hive-server2, hadoop-hdfs-namenode, hue, hadoop-hdfs-secondarynamenode, hadoop-mapreduce-historyserver, oozie, hadoop-yarn-nodemanager, hadoop-yarn-proxyserver, spark-history-server, hadoop-yarn-resourcemanager, spark-master, hbase-master, spark-worker, hbase-regionserver, hbase-rest, hbase-thrift

This is required because if Cloudera services are left to boot during cluster creation, the ssh connection from staging/production server to the master VM of the cluster will fail and the cluster will be destroyed.
## Image creation
For image creation (Cloudera-CDH-5.4.7), following command must be executed:

    snf-mkimage --public --print-syspreps -f -u image_name -t {{token}} -a {{authentication url}} -r image_name /

### Insert into orka_images in database

    sudo -u postgres psql
    \c escience;
    INSERT INTO backend_orkaimage VALUES (9, 'Cloudera-CDH-5.4.7', 'cc86ce72-6cb5-464e-9264-83088fd58921','{"Debian":{"version":"7.8","help":"https://www.debian.org/"},"Hadoop":{"version":"2.6.0-cdh5.4.7","help":"https://hadoop.apache.org/"},"Flume":{"version":"1.5.0-cdh5.4.7","help":"https://flume.apache.org/"},"Hue":{"version":"3.7.0","help":"http://gethue.com/"},"Pig":{"version":"0.12.0-cdh5.4.7","help":"http://pig.apache.org/"},"Hive":{"version":"1.1.0+cdh5.4.7","help":"http://hive.apache.org/"},"Hbase":{"version":"1.0.0-cdh5.4.7","help":"http://hbase.apache.org/"},"Oozie":{"version":"4.1.0-cdh5.4.7","help":"http://oozie.apache.org/"},"Spark":{"version":"1.3.0","help":"http://spark.apache.org/"},"Cloudera":{"version":"5.4.7","help":"http://www.cloudera.com/content/cloudera/en/home.html"}}');
    \q

### Implementation in backend code
cluster_errors_constants.py add the following line inside pithos_images_uuids_properties dictionary

    "cc86ce72-6cb5-464e-9264-83088fd58921": {"role":"cloudera", "tags":"-t preconfig,postconfig", "image":"cloudera"}

Rebuild project

    cd <project_root>
    . prod_rebuild.sh
