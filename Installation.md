## Linux server installation
### Download Zabbix package
* Go to http://repo.zabbix.com/
* Select your system version
* zabbix/
* 5.0/
* ubuntu/
* poo/
* main/
* z/
* zabbix-realease/
* zabbix-release_5.0-1+bionic_all.deb (your Linux version)

### Check your Linux version
`$ cat /etc/lsb-release`

### Download the package in the server
`$ wget http://repo.zabbix.com/zabbix/5.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_5.0-1%2Bbionic_all.deb`

### Update packages
`$ apt-get update`

### Unzip and install
`$ dpkg  –i zabbix-release_5.0-1+bionic_all.deb`

### Install MySQL database
`$ apt-get install mysql-server`

### Install Zabbix Server
`$ apt-get install zabbix-server-mysql`

### Create MySQL database
`$ mysql –uroot –p (Default password is null)`

`> CREATE DATABASE zabbix CHARACTER SET utf8 COLLATE utf8_bin;`

`> CREATE USER admin@localhost`

`> grant all privileges on zabbix.* to admin@localhost \`

`> identified by 'admin';`

`> FLUSH PRIVILEGES;`

In doing so, we create a database called “zabbix” and create a user “admin” with the password “admin”, granting administrator privileges on the database created

Also can use, the follow command to check your database

`> show databases;`


