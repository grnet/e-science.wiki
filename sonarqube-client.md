SonarQube server has been setup on http://83.212.120.11:8008/

***
### Prerequisites
Java (1.8 recommended)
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

### Sonar Runner
1. Download latest sonar runner from  
http://repo1.maven.org/maven2/org/codehaus/sonar/runner/sonar-runner-dist/
2. Save in ~/Downloads (eg. ~/Downloads/sonar-runner-dist-2.4.zip)
3. `sudo cp ~/Downloads/sonar-runner-dist-2.4.zip /opt/`  
`cd /opt/`  
`sudo unzip sonar-runner-dist-2.4.zip`  
`sudo rm sonar-runner-dist-2.4.zip`  
`sudo gedit /opt/sonar-runner-2.4/conf/sonar-runner.properties`  
4. Add the following to sonar-runner.properties  
```
#Configure here general information about the environment, such as SonarQube DB details for example
#No information about specific project should appear here

#----- Default SonarQube server
sonar.host.url=http://83.212.120.11:8008

#----- PostgreSQL
sonar.jdbc.url=jdbc:postgresql://83.212.120.11/sonar

#----- MySQL
#sonar.jdbc.url=jdbc:mysql://localhost:3306/sonar?useUnicode=true&amp;characterEncoding=utf8

#----- Oracle
#sonar.jdbc.url=jdbc:oracle:thin:@localhost/XE

#----- Microsoft SQLServer
#sonar.jdbc.url=jdbc:jtds:sqlserver://localhost/sonar;SelectMethod=Cursor

#----- Global database settings
sonar.jdbc.username=sonar
sonar.jdbc.password=sonarp@ss

#----- Default source code encoding
#sonar.sourceEncoding=UTF-8

#----- Security (when 'sonar.forceAuthentication' is set to 'true')
sonar.login=developer
sonar.password=escience
```