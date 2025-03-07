The proccess for deploying the Geocitizen project in a new machine is detailed here:

## Versions used in the Deployment

- Ubuntu 24.04
- Tomcat 9.0.102
- OpenJDK 21.0.6
- Maven 3.8.7
- PostgreSQL 16.8
- Git 2.43.0

## Setting up the Environment

The first step is to install all the software needed for the deployment, the next commands are used for installing curl, maven, git, postgreSQL and openJDK:

```bash
sudo apt install curl -y
sudo apt install maven -y
sudo apt install git -y
sudo apt install postgresql postgresql-contrib -y
sudo apt install open-jdk -y
```

## Installing Tomcat9

The project runs with Tomcat9, this version of tomcat needs to be installed manually. First, we have to create a new group and user:

```bash
sudo groupadd tomcat
sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat
```

the tag `-s` indicates that the user has no shell, the tag `-d` is for the base directory of the user and the tag `-g` indicates the group.  
Then, we need to download tomcat and extarct it in the path `/opt/tomcat`, to do so, we run these commands:

```bash
cd /tmp
curl -O https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.102/bin/apache-tomcat-9.0.102.tar.gz
sudo mkdir /opt/tomcat
sudo tar xzvf apache-tomcat-*tar.gz -C /opt/tomcat --strip-components=1
```

Next, we need to update the permissions of the files generated for the tomcat user:

```bash
cd /opt/tomcat
sudo chgrp -R tomcat /opt/tomcat
sudo chmod -R g+r conf
sudo chmod g+x conf
sudo chown -R tomcat webapps/ work/ temp/ logs/
```

Then, we need to create the systemd service file, in order to do so, we need to know where java is installed, so we run the command:

```bash
sudo update-java-alternatives -l
```

With that path, we can create the tomcat.service file with the next command:

```bash
sudo nano /etc/systemd/system/tomcat.service
```

In this file, we have to copy and paste the following, replacing the java path:

```bash
[Unit]
Description=Apache Tomcat Web Application Container
After=network.target

[Service]
Type=forking

Environment=JAVA_HOME=*HERE GOES THE JAVA PATH*
Environment=CATALINA_PID=/opt/tomcat/temp/tomcat.pid
Environment=CATALINA_HOME=/opt/tomcat
Environment=CATALINA_BASE=/opt/tomcat
Environment='CATALINA_OPTS=-Xms512M -Xmx1024M -server -XX:+UseParallelGC'
Environment='JAVA_OPTS=-Djava.awt.headless=true -Djava.security.egd=file:/dev/./urandom'

ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh

User=tomcat
Group=tomcat
UMask=0007
RestartSec=10
Restart=always

[Install]
WantedBy=multi-user.target
```

Finally, we need to reload the systemd daemon and start the tomcat service:

```bash
sudo systemctl daemon-reload
sudo systemctl start tomcat
```

## Setting up PostgreSQL

To set up the database, we need to enter PostgreSQL through the command line with:

```bash
sudo -u postgres psql
```

Then, we will create a database and an user, and we'll have to grant privileges to the user in the database to allow the application to connect with it.  
In this case, the database name will be `geocitizen`, the user `geocitizen_user` and the password of the user `1234`:

```bash
CREATE DATABASE geocitizen;
CREATE USER geocitizen_user WITH PASSWORD '1234';
GRANT ALL PIVILEGES ON DATABASE geocitizen TO geocitizen_user;
\c geocitizen postgres
GRANT ALL ON SCHEMA public TO geocitizen_user;
\q
```

## Build and Deployment

The next step is to clone the git repository to make the build, to do so, we run the next commands:

```bash
cd /tmp
git clone https://github.com/Sebasignacioespejo/Pichu.ia.git
```

Then, we need to build the `.war` file with the commands:

```bash
cd Pichu.ia/
mvn install
```

Finally, the last things to do is moving the `.war` file to the tomcat directory and restart the tomcat service:

```bash
sudo mv target/citizen.war /opt/tomcat/webapps/
sudo systemctl restart tomcat
```

With all these steps, you should have the Geocitizen project running correctly in your machine.
