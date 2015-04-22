SonarQube Server has been setup at http://83.212.120.11:8008/

***
### Prerequisites
1. Java (1.8 recommended)
If not installed then  
`sudo gedit /etc/apt/sources.list`  
Add  
`# oracle java`  
`deb http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main`  
`deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main`  
Save and  
`sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886`  
then  
`sudo apt-get update`  
Finally  
`sudo apt-get install oracle-java8-installer`  
`sudo apt-get install oracle-java8-set-default`
2. PostgreSQL (9.x recommended)  
`sudo apt-get install postgresql-9.1 postgresql-client-9.1 postgresql-contrib-9.1`  
`sudo -u postgres psql`  
`CREATE USER sonar WITH ENCRYPTED PASSWORD 'sonarp@ss'
SUPERUSER INHERIT CREATEDB CREATEROLE REPLICATION;`  
`ALTER ROLE sonar VALID UNTIL 'infinity';`  
```
CREATE DATABASE sonar WITH OWNER = sonar
ENCODING = 'UTF8'
TABLESPACE = pg_default
LC_COLLATE = 'en_US.UTF-8'
LC_CTYPE = 'en_US.UTF-8'
CONNECTION LIMIT = -1;
COMMENT ON DATABASE sonar
IS 'sonarqube backend database';
```  
`sudo nano /etc/postgresql/9.1/main/postgresql.conf`  
    listen_addresses = '*'  
`sudo nano /etc/postgres/9.1/main/pg_hba.conf`  
    # IPv4 local connections:  
    host    all             all             all                     trust  
`sudo -u postgres /etc/init.d/postgresql restart`  

### SonarQube
1. Update repository packages  
`sudo nano /etc/apt/sources.list`  
Add  
`deb http://downloads.sourceforge.net/project/sonar-pkg/deb binary/`  
`sudo apt-get update`  
2. Install SonarQube  
`sudo apt-get install sonar`  
Should install in  /opt/sonar
3. Edit configuration at  
/opt/sonar/conf/sonar.properties  
Set   
`sonar.jdbc.username=sonar`  
`sonar.jdbc.password=sonarp@ss`  
`sonar.jdbc.url=jdbc:postgresql://localhost/sonar`  
`sonar.web.port=8008`  
Uncomment the entries if needed.
4. Replace the contents of sonar-runner.properties with
```
#Configure here general information about the environment, such as SonarQube DB details for example
#No information about specific project should appear here

#----- Default SonarQube server
sonar.host.url=http://83.212.120.11:8008

#----- PostgreSQL
sonar.jdbc.url=jdbc:postgresql://83.212.120.11/sonar

#----- Global database settings
sonar.jdbc.username=sonar
sonar.jdbc.password=sonarp@ss

#----- Security (when 'sonar.forceAuthentication' is set to 'true')
sonar.login=developer
sonar.password=escience
```
\5. Update environment variables  
`sudo gedit ~/.profile`  
Add  
`export SONAR_RUNNER_HOME=/opt/sonar-runner-2.4`  
`PATH="/opt/sonar-runner-2.4/bin:$PATH"` then  
`sudo gedit ~/.bashrc`  
Add  
`export SONAR_RUNNER_HOME=/opt/sonar-runner-2.4`  
Relog the VM or source them both `. ~/.profile` `. ~/.bashrc`

### Configure the project
1. Create a sonar-project.properties file at the root of the e-science project (<e-science>/sonar-project.properties)
2. Add the following to sonar-project.properties  
```
# must be unique in a given SonarQube instance
sonar.projectKey=<your_key>:escience
# this is the name displayed in the SonarQube UI
sonar.projectName=<your_key>
sonar.projectVersion=0.2
# only one laguage can be specified, if multi-language project do not define this property
#sonar.language=java
#sonar.language=py
sonar.java.source=1.8
sonar.py.source=2.7
 
# Path is relative to the sonar-project.properties file. Replace "\" by "/" on Windows.
# Since SonarQube 4.2, this property is optional if sonar.modules is set. 
# If not set, SonarQube starts looking for source code from the directory containing 
# the sonar-project.properties file. . = 'all'
sonar.sources=ember_django/backend,orka/orka/,pithosfs/java
 
# Encoding of the source code. Default is default system encoding
sonar.sourceEncoding=UTF-8
```
\<your_key\> must be unique so choose your repo name (eg. sonar.projectKey=ioannisstenos:pithosfs or sonar.projectKey=dimitriskel:pithosfs)  
\3. Running Analysis.  
Navigate to \<e-science\> from shell and  
`sonar-runner`

### Eclipse/Aptana plugin
1. Install the plugin  
Help > Eclipse Marketplace > Search: sonarqube > Install  
or   
Help > Install New Software > Work with: http://dist.sonar-ide.codehaus.org/eclipse/ > Select SonarQube, Java, Python > Install
2. From inside Eclipse/Aptana Menu > Window > Preferences > SonarQube > Servers > Add/Edit > http://83.212.120.11:8008 > Userame: developer Password: escience > Test Connection > Finish  
3. Link project to sonarqube project  
Right-click the java project in Eclipse/Aptana > Configure > Associate with SonarQube: \<your_key\>  
then  
Right-click the java project in Eclipse/Aptana > SonarQube > Analyze to run a local analysis (results won't be uploaded to SonarQube server)  
You need to shell to <e-science>/pithosfs/java/ and run sonar-runner to update the server.