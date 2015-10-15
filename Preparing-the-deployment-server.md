## CentOS settings

Based on CentOS minimal install.

```
sudo yum update
sudo yum groupinstall "Base"
```

### Disable SeLinux

    sudo sestatus
    sudo vim /etc/sysconfig/selinux
    sudo reboot

### Disable firewall

    sudo systemctl disable firewalld

### Install fail2ban

Fail2ban prevents SSH brute-force attacks.

    sudo yum install epel-release
    sudo yum update
    sudo yum install fail2ban -y
    # To configure the fail2ban properties:
    sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
    sudo vim /etc/fail2ban/jail.local
    sudo systemctl restart fail2ban.service

## Install Oracle Java JRE

    cd ~
    wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F; oraclelicense=accept-securebackup-cookie" \
    "http://download.oracle.com/otn-pub/java/jdk/8u60-b27/jre-8u60-linux-x64.rpm"

    sudo yum localinstall jre-8u60-linux-x64.rpm

    sudo rm jre-8u60-linux-x64.rpm

## Install Apache Tomcat 8

    cd /opt
    wget http://ftp.cixug.es/apache/tomcat/tomcat-8/v8.0.26/bin/apache-tomcat-8.0.26.tar.gz
    tar xzf apache-tomcat-8.0.26.tar.gz

    echo "export CATALINA_HOME=\"/opt/apache-tomcat-8.0.26\"" >> ~/.bashrc
    source ~/.bashrc

    cd /opt/apache-tomcat-8.0.26
    ./bin/startup.sh

### Setup user accounts

Edit ``conf/tomcat-users.xml`` file and paste inside ``<tomcat-users> </tomcat-users>`` tags.

    <!-- user manager can access only manager section -->
    <role rolename="manager-gui" />
    <user username="manager" password="_SECRET_PASSWORD_" roles="manager-gui" />

    <!-- user admin can access manager and admin section both -->
    <role rolename="admin-gui" />
    <user username="admin" password="_SECRET_PASSWORD_" roles="manager-gui,admin-gui" />

## Install MySQL Server

    sudo rpm -Uvh http://dev.mysql.com/get/mysql-community-release-el7-5.noarch.rpm
    sudo yum update
    sudo yum install mysql-server
    
    sudo /sbin/service mysqld start
    sudo /usr/bin/mysql_secure_installation

    sudo chkconfig mysqld on

### Create MySQL user and database

    CREATE USER 'emovix'@'localhost' IDENTIFIED BY 'em0v1x';
    GRANT ALL PRIVILEGES ON * . * TO 'emovix'@'localhost';
    FLUSH PRIVILEGES;

    mysql -h localhost -u emovix -p
    CREATE DATABASE emovix;

## Install MongoDB

[Detailed instructions](https://docs.mongodb.org/v3.0/tutorial/install-mongodb-on-red-hat/)
[Detailed instructions](http://docs.mongodb.org/master/tutorial/install-mongodb-on-red-hat/?_ga=1.250292613.2067576636.1438605551)

    sudo vim /etc/yum.repos.d/mongodb-org-3.0.repo

Add this to the file:

    [mongodb-org-3.0]
    name=MongoDB Repository
    baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.0/x86_64/
    gpgcheck=0
    enabled=1

Then:

    sudo yum update
    sudo yum install -y mongodb-org
    sudo service mongod start

    # To check MongoDB logs
    tail -f /var/log/mongodb/mongod.log

    # To start MongoDB at system startup
    sudo chkconfig mongod on

### Create unique index

    mongo
    use emovix
    db.twitterStatus.createIndex( { "id": 1 }, { unique: true } )

### Install Mongo Express

[Mongo Express](https://www.npmjs.com/package/mongo-express) is a GUI for MongoDB.

    sudo yum -y install python-pip
    sudo yum install nodejs
    sudo yum install npm
    sudo yum install git
    sudo npm install -g forever

    npm install mongo-express
    cd node_modules/mongo-express/
    forever start app.js

# Python

    sudo yum -y install python-pip
    sudo yum install python-devel

Remove Insecure Platform Warning:

    sudo pip install requests==2.5.3

# Install eMOVIX applications

    sudo yum -y install git
    sudo mkdir /opt/emovix
    sudo chown -R jordi:jordi /opt/emovix/
    cd /opt/emovix
    git clone https://github.com/eMOVIX/emovix-twitter-streaming.git
    git clone https://github.com/eMOVIX/emovix-twitter-search.git
    
Edit config.json files with your data:

    vim /opt/emovix/emovix-twitter-streaming/config.json
    vim /opt/emovix/emovix-twitter-search/config.json


# Install Supervisor

[Setting Up Python and Supervisor on CentOS](https://rayed.com/wordpress/?p=1496)

[Monitoring Processes with Supervisord](https://serversforhackers.com/monitoring-processes-with-supervisord)

    sudo pip install supervisor
    echo_supervisord_conf > supervisord.conf
    sudo mv supervisord.conf /etc/supervisord.conf
    sudo mkdir /etc/supervisord.d/
    sudo vim /etc/supervisord.conf

Add these lines at the end of the file:

    [include]
    files = /etc/supervisord.d/*.conf

## Setup Supervisor to run automatically

    sudo vim /etc/rc.d/init.d/supervisord

    #!/bin/sh
    #
    # /etc/rc.d/init.d/supervisord
    #
    # Supervisor is a client/server system that
    # allows its users to monitor and control a
    # number of processes on UNIX-like operating
    # systems.
    #
    # chkconfig: - 64 36
    # description: Supervisor Server
    # processname: supervisord

    # Source init functions
    . /etc/rc.d/init.d/functions

    prog="supervisord"

    prefix="/usr/"
    exec_prefix="${prefix}"
    prog_bin="${exec_prefix}/bin/supervisord"
    PIDFILE="/var/run/$prog.pid"

    start()
    {
           echo -n $"Starting $prog: "
           daemon $prog_bin --pidfile $PIDFILE
           [ -f $PIDFILE ] && success $"$prog startup" || failure $"$prog startup"
           echo
    }

    stop()
    {
           echo -n $"Shutting down $prog: "
           [ -f $PIDFILE ] && killproc $prog || success $"$prog shutdown"
           echo
    }

    case "$1" in

     start)
       start
     ;;

     stop)
       stop
     ;;

     status)
           status $prog
     ;;

     restart)
       stop
       start
     ;;

     *)
       echo "Usage: $0 {start|stop|restart|status}"
     ;;

    esac


    sudo chmod +x /etc/rc.d/init.d/supervisord
    sudo chkconfig --add supervisord
    sudo chkconfig supervisord on
    sudo service supervisord start

## Add desired applications

    sudo vim /etc/supervisord.d/emovix_twitter_streaming.conf

    [program:emovix_twitter_streaming]
    directory=/opt/emovix/emovix-twitter-streaming
    command=/usr/bin/python emovix_twitter_streaming.py
    autostart=true
    autorestart=unexpected
    redirect_stderr=True

    sudo vim /etc/supervisord.d/mongo_express.conf

    [program:mongo_express]
    directory=/opt/emovix/node_modules/mongo-express
    command=/usr/bin/node app
    autostart=true
    autorestart=unexpected
    redirect_stderr=True

    sudo supervisorctl
    supervisor> reread
    supervisor> add emovix_twitter_streaming
    supervisor> add mongo_express
    supervisor> status

# Install Nginx

    sudo yum install epel-release
    sudo yum install nginx
    sudo chkconfig nginx on
    sudo service nginx start
