for the latest mysql DB use MariaDB

## Install DB
sudo apt-get install mariadb-server mariadb-client

## Run the client
sudo mysql
<br>
### Create user and permissions
CREATE DATABASE IF NOT EXISTS PaloAltoHomeUserID /*!40100 DEFAULT CHARACTER SET latin1 */; <br>
USE PaloAltoHomeUserID; <br>
CREATE USER 'PANuser'@'%' IDENTIFIED BY 'password';<br>
GRANT create, insert, delete, update, select on PaloAltoHomeUserID.\* to 'PANuser'@'%' ;<br>
FLUSH privileges;<br>
exit<br>

## Edit the my.cnf so as to listen on the IP not the loopback.

sudo vi /etc/mysql/my.cnf

### Add the following section to the bottom of the file.
[mysqld]<br>
bind-address = \<host ip\>

## Restart the service, and check port and ip.
netstat -an |grep 3306   -  _shows loopback_ <br>
<br>
sudo service mysql stop<br>
sudo service mysql start<br>
<br>
netstat -an |grep 3306   -  _shows real IP_<br>
