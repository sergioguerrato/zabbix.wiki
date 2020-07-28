## FortiGate device in Zabbix server configuration

Always to configure a device in our Zabbix server, we need first to prepare this host device to collect and send data via `SNMP`.

```
"Simple Network Management Protocol (SNMP) is a way for different devices on a network to
 share information with one another. It allows devices to communicate even if the devices 
are different hardware and run different software."

source: https://www.auvik.com/franklymsp/blog/network-basics-what-is-snmp/
```

In the case, the FortiNet company provid this feature in your FortiGates devices. I will be working here with a FotiGate 100F, one of some are used in my corporation group.


Inside FortiGate, we need to access `Network -> Interfaces -> Local Network(lan)` and enable `SNMP` flag.

![](https://i.imgur.com/J69ekKu.png)

Then, we need to create a community in `System -> SNMP`

![](https://i.imgur.com/gJzTKCZ.png)


To create the community, you need to know that, your community name will be the link with Zabbix server template, and if you set different names, it wouldn't work!

The IP Address field means to your Zabbix server IP followed by the server subnet mask. So in my case, `10.0.0.21 255.255.255.0`

In my exemple too, I keep default ports

![](https://i.imgur.com/lMEgCik.png)