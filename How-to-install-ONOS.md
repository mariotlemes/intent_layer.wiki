## Install ONOS controller inside OSM VM.

Download the onos image

```
sudo docker pull onosproject/onos
```

Run a single instace of ONOS

```
sudo docker run -t -d -p 8181:8181 -p 8101:8101 -p 5005:5005 -p 830:830 --name onos onosproject/onos
```

Ensure that the container is up and running with sudo docker ps:

![Result of sudo docker ps](https://github.com/mariotlemes/intent_layer/blob/master/fig/docker-ps.png)

To access the ONOS UI, first it is necessary open ports in Google Cloud Plataform. Then, create an firewall rule to permit ingress traffic (source: 0.0.0.0/0) on 8181/TCP.

![firewall rule](https://github.com/mariotlemes/intent_layer/blob/master/fig/firewall.png)


In our case, the IP 34.95.230.233 is the public IPv4 address OSM VM. Then, we type http://34.95.230.233:8181/onos/ui. From there we will log in to the system, the default username is `onos` and the password is `rocks`.

![Onos ui](https://github.com/mariotlemes/intent_layer/blob/master/fig/onos-ui.png)





