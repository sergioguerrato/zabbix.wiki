# Grafana installation and configuration in Zabbix server
## Installation
### Access Zabbix terminal
Can be by PuTTY SSH

### Access tmp
`$ cd/tmp`

### Download Grafana package
```
$ sudo apt-get install -y adduser libfontconfig1
$ wget http://dl.grafana.com/oss/release/grafana_7.1.1_amd64.deb
```

### Unzip package
`$ sudo dpkg -i grafana_7.1.1_amd64.deb`

### Configure Grafana boot
`$ /bin/systemctl daemon-reload`

`$ /bin/systemctl enable grafana-server`

### Start Grafana server
`$ /bin/systemctl start grafana-server`

### Install Grafana-Zabbix plugin
`$ grafana-cli plugins install alexanderzobnin-zabbix-app`

### Restart Grafana server
`$ service grafana-server restart`

## Configuration

Now, after all installation process end, is possible to access Grafana server via browser. For that, you must browse http://SERVERIP:3000, where SERVERIP refer to the server Grafana was installed and the default port is 3000.

In my case, I made it on Zabbix server itself, so I'll access by http://10.0.0.21:3000.

Default access,
```
User: admin
Password: admin
```

### Plugins
First step after access your Grafana server is enable Zabbix plugin in `Apps` tab, in `Menu -> Plugins`.

In case of error message when set your plugin, I suggest install a `oldest` version, for that use
`$ grafana-cli plugins install alexanderzobnin-zabbix-app v3.10.1`

### DataSources
Access `DataSources` in Menu to create a new `DataSource`. It will be responsible to link your Zabbix server and Grafana.

Name your DataSource as you prefer. Select `Zabbix` type that was created after plugin installation.

Add URL with `api_jsonrpc.php` file in the end. In my case,

`http://10.0.0.21/zabbix/api_jsonrpc.php`

Access Type: `direct`

To finish, in Zabbix API Details, set Zabbix server user and password.

![](https://i.imgur.com/DhRzOQf.png)

Hit `Add` and your DataSource will be created!


## Monitoring
### Dashboards
With all configurations done, we can now create Dashboards. For that, go to menu `Dashboards -> New` (can be imported too, in `Import`).

See that have many differents types of values visualizations forms and can add more with plugins.

Each panel can be edited by hitting your title and selecting `Edit`. The main setting to bring especifics features and values you want monitoring from zabbix server stays in `Metrics` tab. In there, you must select your datasource created in `Panel data source`, next set `Group`,`Host`, `Aplication` and `Item` that want monitoring. Now you can see that the panel value has already changed (only if the communication between Zabbix and Grafana really works) so can be customizing the way informations shall be displayed by accessing the other tabs.

![](https://i.imgur.com/97VS6qW.png)

![](https://i.imgur.com/8JOPDRO.png)




