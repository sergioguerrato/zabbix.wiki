Este erro pode acontecer caso tente instalar o MariaDB no mesmo servidor que está seu MySQL.

![image](https://user-images.githubusercontent.com/65548365/202458609-f00e1ae5-ca79-4d6e-90fc-c05d29297480.png)

Mesmo que tente desinstalar o MariaDB e reinstalar o MySQL, o erro continuará aparecendo.

Para resolver precisamos seguir os seguintes passos:

Primeiramente, vamos remover todos os processos do mysql instalados no servidor.

`sudo apt-get --purge autoremove "^mysql.*"` 

Baixe a versão stable de pacote mysql-apt-config_0.8.15-1_all.deb

`sudo wget https://dev.mysql.com/get/mysql-apt-config_0.8.15-1_all.deb`

Instale o pacote baixado:

`sudo dpkg -i mysql-apt-config_0.8.15-1_all.deb`

Atualize o apt package cache para fazer o novo pacote ficar disponível

`sudo apt update`

Instale o MySQL executando:

`sudo apt-get update`

`sudo apt-get install mysql-server mysql-client`

Cheque o status do mysql:

`sudo service mysql status`
