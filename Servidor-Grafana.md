# Instalação e configuração do Grafana server em servidor Zabbix
## Instalação
### Acessar Zabbix via terminal
Pode ser pelo PuTTY via SSH

### Acessar diretório tmp

`$ cd /tmp`

### Download do pacote Grafana
```
sudo apt-get install -y adduser libfontconfig1
wget https://dl.grafana.com/oss/release/grafana_7.1.1_amd64.deb
```

### Descompactar o pacote
`$ sudo dpkg -i grafana_7.1.1_amd64.deb`

### Configurar o boot do Grafana
`$ /bin/systemctl daemon-reload`
`$ /bin/systemctl enable grafana-server`

### Iniciar o Grafana server
`$ /bin/systemctl start grafana-server`

### Instalar plugin Grafana-Zabbix
`$ grafana-cli plugins install alexanderzobnin-zabbix-app`

### Reiniciar o serviço do servidor
`$ service grafana-server restart`

## Configuração

Já é possível acessar o Grafana através do seu navegador. Para isso basta entrar pelo `http://SERVERIP:3000`, onde `SERVERIP` remete ao ip do servidor que realizou a instalação do Grafana e a porta padrão de instalação é `3000`. No meu caso fiz a instalação no próprio servidor Zabbix.
Por padrão, o acesso ao servidor é,
```
User: admin
Password: admin
```

### Plugins
O primeiro passo após acessar seu Grafana, é selecionar no menu `Plugins` e realizar a ativação do plugin Zabbix na aba `Apps`.
Caso tenha algum problema durante a ativação do plugin na interface Grafana, recomendo reinstalar uma versão mais antiga em seu servidor, para isso utilize o comando,

`$ grafana-cli plugins install alexanderzobnin-zabbix-app v3.10.1`


### DataSource

Para a criação de uma datasource, deve acessar novamente o menu e selecionar `DataSources`. Ela será responsável por realizar o link entre seu servidor Zabbix e o Grafana. Nomeie sua datasource como preferir. Selecione a tipagem`Zabbix` que foi criada com a instalação do plugin.

Adicione a `url` do arquivo `api_jsonrpc.php`. Para isso basta acrescenta-lo após ao final da `url` de acesso ao servidor Zabbix, no meu caso

` http://10.0.0.21/zabbix/api_jsonrpc.php`

Tipo de acesso: `direct`.

Por fim, em `Zabbix API Details`, adicione o usuário e senha de acesso ao seu servidor Zabbix.

![](https://i.imgur.com/DhRzOQf.png)

Após isso, clique em `Add` e sua Database estará criada!

## Monitoramento
### Dashboards
Com todas as configurações realizadas, podemos agora estar criando dashboards. Para isso iremos no menu, `Dashboards -> New` (pode estar importando uma também em `Dashboards->Import`).

Ao adicionar uma nova, verá que já está disponível uma série de tipos diferentes de formas de serem apresentados os dados recebidos pelo Zabbix. É possível adicionar mais modelos através da instalação de plug-ins.

Cada painel pode ser editado clicando em seu título e selecionando `Edit`. A principal configuração para poder visualizar os dados fornecidos pelo Zabbix se encontra na aba `Metrics`. É necessário estar selecionando o DataSource criado em `Panel data source`, em seguida selecione o `Group`, `Host`, `Aplication` e `Item` que deseja monitorar. Verá que o valor exibido já será alterado, caso realmente a coleta e a transferência de dados estejam todas corretas, então basta estar personalizando a forma como quer que sejam apresentadas as informações alterando as demais abas.

![](https://i.imgur.com/97VS6qW.png)

![](https://i.imgur.com/8JOPDRO.png)
