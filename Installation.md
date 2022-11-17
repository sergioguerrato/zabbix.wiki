## Linux server installation
### Download Zabbix package
* Go to http://repo.zabbix.com/
* Select your system version
* zabbix/
* 5.0/
* ubuntu/
* pool/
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

```
> CREATE DATABASE zabbix CHARACTER SET utf8 COLLATE utf8_bin;

> CREATE USER admin@localhost

> grant all privileges on zabbix.* to admin@localhost \

> identified by 'admin';

> FLUSH PRIVILEGES;
```

In doing so, we create a database called “zabbix” and create a user “admin” with the password “admin”, granting administrator privileges on the database created

Also can use the follow command to check your database

`> show databases;`

And 'quit' to leave

`> quit;`

### Import MySQL tables
`$ cd /usr/share/doc/zabbix-server-mysql`

`$ zcat create.sql.gz | mysql –uroot zabbix`

### Check tables creation
`$ mysql –uroot`
```
> use zabbix;
> show tables;
```

### Install PHP
`$ apt-get install php7.0 php7.0-mysql php7.0-bcmath php7.0-gd php7.0-mbstring php7.0-xml php7.0-gettext php7.0-ldap`

In my case, I used PHP 7.0, but if you have any error message, I recommend search for a newest version

To search, use

`$ apt search php`

### Install Apache 2.0
`$ apt install apache2 libapache2-mod-php7.0`

### php.ini
See below my php.ini configuration

`$ vi /etc/php/7.0/apache2/php.ini`
```
	memory_limit = 128M
	post_max_size = 8M
	upload_max_filesize = 2M
	date.timezone = ‘America/Sao_Paulo’
```
### Install Frontend
`$ apt-get install zabbix-frontend-php`

### Enable Zabbix boot
`$ systemctl enable zabbix-server`

### Start Zabbix Server service
`$ service zabbix-server start`

Now your server is running and we can access by browser! For this, we need to browse `http://SERVERIP/zabbix` where `SERVERIP` is the Zabbix server ip.

### Server ip 
To find your server ip use
`$ ip a s`

In my case, as my server is located in a big corpotarive network, I did a previus configuration to set my ip to `10.0.0.21`, because I know it's avaible

![](https://i.imgur.com/VdMZ7XB.png)

Noting that, `/24` makes reference to subnet mask `255.255.255.0`

### Access

So, in this case, I will browse at `http://10.0.0.21/zabbix`

Default access,
```
URL: http://SERVERIP/zabbix
Username: Admin
Password: zabbix
```

### Settings

As soon as you login, you will be asked to check the server settings and configure the database

In my database exemple, it was
```
	Database: MYSQL
	Database host: localhost
	Port: 0 (default)
	Database name: zabbix
	User: admin
	Password: admin
```

After the settings was finished, your Zabbix Server is ready and you can login again to make the host and templates configurations!

### Troubles
If server have troubles to run, check if all settings are correct, using the command

`$ vim /etc/zabbix/zabbix_server.conf`

You can also check server logs

`$ tail –f /var/log/zabbix/zabbix-server.log`

Zabbix-server is not running:
Usually, incorrect data in the Zabbix configuration file and database results in the Zabbix server is not running error.
To clarify, if there is any difference in database parameters in /etc/zabbix/web/zabbix.conf.php and /etc/zabbix/zabbix_server.conf or change in any of the values in configuration result in this error.

To fix, you need to check if all your server network info and database info are updated in both files `/etc/zabbix/web/zabbix.conf.php` and `/etc/zabbix/zabbix_server.conf`

`ZBX_SERVER = '**your zabbix ip address or name**';
ZBX_SERVER_PORT = '10051';
ZBX_SERVER_NAME = '**your zabbix hostname**'; `

![image](https://user-images.githubusercontent.com/65548365/202463260-408b2970-782c-4985-85ec-8573993050a3.png)
