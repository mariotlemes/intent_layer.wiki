## Adding a SDN controller to OSM

In VM with OSM, type the following command. The **--url** options contains the IPv4 address for OSM, and the **--user** and **--password** are the credentials to access.

```
osm sdnc-create --name onos --type onos_vpls --url http://10.158.0.9 --user admin --password admin
```

The registered SDN Controllers could be view in Open Source Mano Dashboard (http:<IP_ADDRESS_OSM>/snd/details). Remember to alter IP_ADDRESS_OSM to suitable OSM IPv4 address. 

![SND controller in OSM](https://github.com/mariotlemes/intent_layer/blob/master/fig/snd-controller.png)

## Associate the SDN controller to a VIM

To associate the SDN controller to a concrete VIM, the VIM must be updated. In this case, the name of VIM is openstack.

```
osm vim-update openstack --sdn_controller onos

```

[Reference](https://osm.etsi.org/docs/user-guide/latest/04-vim-setup.html#sdn-assist)

