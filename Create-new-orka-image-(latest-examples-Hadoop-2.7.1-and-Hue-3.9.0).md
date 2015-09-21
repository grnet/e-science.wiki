# Hadoop Base image (General instructions and example for Hadoop-2.7.1)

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

## Downloading and installing Hadoop and dependencies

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


## Installing Flume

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