for the latest mysql DB use MariaDB

## Install DB
sudo apt-get install mariadb-server mariadb-client

## Run the client
sudo mysql

### Create user and permissions
CREATE DATABASE IF NOT EXISTS `PaloAltoHomeUserID` /*!40100 DEFAULT CHARACTER SET latin1 */;
USE PaloAltoHomeUserID; 
CREATE USER 'PANuser'@'%' IDENTIFIED BY 'password';
GRANT create, insert, delete, update, select on PaloAltoHomeUserID.* to 'PANuser'@'%' ;
FLUSH privileges;
exit

## Edit the my.cnf so as to listen on the IP not the loopback.

sudo vi /etc/mysql/my.cnf

### Add the following section to the bottom of the file.
[mysqld]
bind-address = <host ip>

## Restart the service, and check port and ip.
netstat -an |grep 3306   _shows loopback_

sudo service mysql stop
sudo service mysql start

netstat -an |grep 3306 _shows real IP_
