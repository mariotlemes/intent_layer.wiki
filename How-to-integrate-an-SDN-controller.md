In VM with OSM, type the following command. The **--url** options contains the IPv4 address for OSM, and the **--user** and **--password** are the credentials to access.

```
osm sdnc-create --name onos --type onos_vpls --url http://10.158.0.9 --user admin --password admin
```

The registered SDN Controllers could be view in Open Source Mano Dashboard (http:<IP_ADDRESS_OSM>/snd/details). Remember to alter IP_ADDRESS_OSM to suitable OSM IPv4 address. 

![SDN controller with enabled status](https://github.com/mariotlemes/intent_layer/blob/master/fig/registered-sdn-controller.png)
