![image](https://user-images.githubusercontent.com/65548365/202458609-f00e1ae5-ca79-4d6e-90fc-c05d29297480.png)

This error could appear if you try to install MariaDB on the same server that MySQL is already installed.

Even if you try to remove MariaDB and reinstall MySQL, it will still happening.

To fix it we need to: 

Firstly, we will remove all preceding mysql installed on the host.

`sudo apt-get --purge autoremove "^mysql.*"` 

Dowload the stable package mysql-apt-config_0.8.15-1_all.deb from

<sudo wget https://dev.mysql.com/get/mysql-apt-config_0.8.15-1_all.deb>

Install the downloaded release package:

<sudo dpkg -i mysql-apt-config_0.8.15-1_all.deb>

Refresh your apt package cache to make the new software packages available

<sudo apt update>

Install MySQL by executing:

<sudo apt-get update  > 
<sudo apt-get install mysql-server mysql-client>

Check mysql status:

<sudo service mysql status>
