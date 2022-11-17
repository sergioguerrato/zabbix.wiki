## Instalação Servidor Zabbix em Linux
### Download do pacote do Zabbix
* Entra em http://repo.zabbix.com/
* Clica nas opções para ir selecionando a versão que deseja
* zabbix/
* 5.0/
* ubuntu/
* pool/
* main/
* z/
* zabbix-realease/
* zabbix-release_5.0-1+bionic_all.deb (your Linux version)

### Verificar a versão do seu Linux
`$ cat /etc/lsb-release`

### Carregar pacote no servidor
`$ wget http://repo.zabbix.com/zabbix/5.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_5.0-1%2Bbionic_all.deb`

### Atualizar lista de pacotes
`$ apt-get update`

### Descompactar e instalar
`$ dpkg  –i zabbix-release_5.0-1+bionic_all.deb`

### Instalar banco de dados MySQL
`$ apt-get install mysql-server`

### Instalar Zabbix Server
`$ apt-get install zabbix-server-mysql`

### Criar banco de dados MySQL
`$ mysql –uroot –p (Default password is null)`

```
> CREATE DATABASE zabbix CHARACTER SET utf8 COLLATE utf8_bin;

> CREATE USER admin@localhost

> grant all privileges on zabbix.* to admin@localhost \

> identified by 'admin';

> FLUSH PRIVILEGES;
```

Dessa forma, criamos um database nomeado “zabbix” e criamos um usuário “admin” com senha “admin” concedendo privilégios de administrador no database criado.

Dentro do banco de dados pode utilizar o comando

`> show databases;`

Para confirmar a criação do database

E 'quit' para sair

`> quit;`

### Realizar a importação das tabelas mysql
`$ cd /usr/share/doc/zabbix-server-mysql`

`$ zcat create.sql.gz | mysql –uroot zabbix`

### Para checar a criação das tabelas
`$ mysql –uroot`
```
> use zabbix;
> show tables;
```

### Instalar PHP
`$ apt-get install php7.0 php7.0-mysql php7.0-bcmath php7.0-gd php7.0-mbstring php7.0-xml php7.0-gettext php7.0-ldap`

Nesse exemplo utilizo o PHP 7.0 mas se der erro ao instalar, sugiro procurar a versão mais recente

Para procurar basta usar o comando:

`$ apt search php`

### Instalar Apache 2.0
`$ apt install apache2 libapache2-mod-php7.0`

### php.ini
Segue minha configuração do php.ini

`$ vi /etc/php/7.0/apache2/php.ini`
```
	memory_limit = 128M
	post_max_size = 8M
	upload_max_filesize = 2M
	date.timezone = ‘America/Sao_Paulo’
```
### Instalar o Frontend
`$ apt-get install zabbix-frontend-php`

### Habilitar o boot do Zabbix
`$ systemctl enable zabbix-server`

### Iniciar Zabbix server
`$ service zabbix-server start`

Agora o servidor já está funcionando e podemos acessá-lo através do navegador! 

Para acessá-lo precisamos entrar em, http://SERVERIP/zabbix, onde SERVERIP equivale ao ip do servidor zabbix instalado

### Ip do servidor 
Para descobrir o ip do seu servidor, use
`$ ip a s`

No meu caso, como meu servidor está dentro de uma rede empresarial já fiz a pré configuração para deixar o ip fixo em 10.0.0.21 pois eu sabia que era um ip disponível

![](https://i.imgur.com/VdMZ7XB.png)

Lembrando que o `/24` na frente do ip é referente à máscara de sub rede `255.255.255.0`

### Acesso

Portanto, seguindo nosso exemplo, estaremos navegando em `http://10.0.0.21/zabbix`

Acesso padrão,
```
URL: http://SERVERIP/zabbix
Username: Admin
Password: zabbix
```

### Configurações

Logo que entrar será solicitado para conferir os dados do servidor e configurar o database

Em nosso exemplo ficamos então
```
	Database: MYSQL
	Database host: localhost
	Port: 0 (default)
	Database name: zabbix
	User: admin
	Password: admin
```

Depois de terminar as configurações, seu Servidor Zabbix está pronto. Pode estar logando novamente agora, para realizar as configurações dos hosts e templates!

### Problemas
Zabbix-server is not running:

Normalmente, dados incorretos no arquivo de configuração do Zabbix e no banco de dados resultam no erro "Zabbix-server is not running".
Para esclarecer, se houver alguma diferença nos parâmetros do banco de dados em /etc/zabbix/web/zabbix.conf.php e /etc/zabbix/zabbix_server.conf ou alteração em qualquer um dos valores na configuração resultará neste erro.

Para corrigir, você precisa verificar se todas as informações de rede do servidor e informações do banco de dados estão atualizadas nos arquivos `/etc/zabbix/web/zabbix.conf.php` e `/etc/zabbix/zabbix_server.conf`


`ZBX_SERVER = '**your zabbix ip address or name**';`

`ZBX_SERVER_PORT = '10051';`

`ZBX_SERVER_NAME = '**your zabbix hostname**'; `


![image](https://user-images.githubusercontent.com/65548365/202463260-408b2970-782c-4985-85ec-8573993050a3.png)

Você também pode checar os logs:

`$ tail –f /var/log/zabbix/zabbix-server.log`




