## FortiGate device in Zabbix server configuration

### SNMP
Always to configure a device in our Zabbix server, we need first to prepare this host device to collect and send data via `SNMP`.

```
"Simple Network Management Protocol (SNMP) is a way for different devices on a network to
 share information with one another. It allows devices to communicate even if the devices 
are different hardware and run different software."

source: https://www.auvik.com/franklymsp/blog/network-basics-what-is-snmp/
```
### FortiGate Configuration
In the case, the FortiNet company provid this feature in your FortiGates devices. I will be working here with a FotiGate 100F, one of some are used in my corporation group.


Inside FortiGate, we need to access `Network -> Interfaces -> Local Network(lan)` and enable `SNMP` flag.

![](https://i.imgur.com/fO5Vxl2.png)

Then, we need to create a community in `System -> SNMP`

![](https://i.imgur.com/gJzTKCZ.png)


To create the community, you need to know that, your community name will be the link with Zabbix server template, and if you set different names, it wouldn't work!

The IP Address field means to your Zabbix server IP followed by the server subnet mask. So in my case, `10.0.0.21 255.255.255.0`

In my exemple too, I keep default ports

![](https://i.imgur.com/lMEgCik.png)

### Zabbix Configuration

Ok! Now your device is prepared to send informations to Zabbix. Next step is prepare Zabbix to receive it!

For that, we access our Zabbix server by browsing server HTTP address. In my case http://10.0.0.21/zabbix

#### Group
So, the first feature you must create is a Group. As I'm responsible for many FortiGate devices of all our stores, I made a Group called FortiGates and will atrach all Fortinet devices to it.
To create a Group need go to `Configuration -> Hosts groups`.

#### Template
Next, we need to create a Template, it will be responsible to link our community device with server. So in this case, I will need to create a template to each device I need to monitoring
To create a new template go to `Configurations -> Templates -> Create template`

Name your template, set the group FortiGates and if you have a previously created host can set it too.

Now we need to crate the template's `aplications` and `items` to make it works. `Items` are features that will receive from your device and it can be analized or graphed. `Aplications` are kind a group of `items`, sorting it by a common feature.
For exemple, in my Zabbix server I created a `aplication` called `Fortinet Performance` and atrach it 7 features (`items`), among them, `Current RAM Usage`, `Current CPU Util`, `Used storage space`, among others. Then, you can custom your `items` and `aplications` as you want. 

Noting that, to create an `item` you need to set an preseted key, provided by Zabbix, to make the server "understand" what feature your are requesting. See some exemples I use,

```
• fortinetCurrentConnections
• fortinetCurrentCPUUtil
• fortinetCurrentRAMUtil
• SysmFirmwareVersion
• fortinetUpTime
• fortinetUsedStorage-percent
• SysmSerialNumber
• icmpping
• fortinetTotalStorage
• fortinetUsedStorage

```

Before finalizing the template, you must go to "Macros" tab and add a macro called `{$SNMP_COMMUNITY}`, it value must be same that the device community name! So in my example, `{$SNMP_COMMUNITY} = fortigate_company_1`


![](https://i.imgur.com/aK6jpkz.png)

Now you can finish the template creation hitting `add` button

#### Hosts
And finally, time to create our host. To do it, go to `Configurations -> Hosts -> Create Host`

Name your host different of template name. Atrach our FortiGates group on it and by default ip `127.0.0.1` is set for "Agent Interfaces". Remove this ip and in the `INTERFACES SNMP` you must set your device ip with default port 161.

In templates tab you must atrach our previously created template.

Then you can hit `add`to create your new host!

With all these settings in place, we can access `Settings -> Hosts` tab and then it should appear that way

![](https://i.imgur.com/Rpt0T4l.png)

### Troubles

If the SNMP button is red, it is probably due to some wrong setting in FortiGate, which is not communicating correctly.

Now, if a few minutes pass and your host's button doesn't light up, neither green nor red. There must be some flaw in the configuration of Zabbix, that is not recognizing the `items` to be collected.
