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

## Configure ONOS from CLI

Connect with ssh to onos instance. The password is `karaf`:

```
ssh -p 8101 karaf@172.17.0.1
```

You will see:

![onos cli](https://github.com/mariotlemes/intent_layer/blob/master/fig/onos-cli.png)

Apps activate from ONOS CLI:

```
app activate org.onosproject.drivers.polatis.openflow
app activate org.onosproject.pipelines.basic
app activate org.onosproject.fwd
app activate org.onosproject.openflow
app activate org.onosproject.openflow-message
app activate org.onosproject.ofagent
app activate org.onosproject.workflow.ofoverlay
```

The output:

![apps](https://github.com/mariotlemes/intent_layer/blob/master/fig/apps.png)


## Access ONOS UI

In our case, the IP 34.95.230.233 is the public IPv4 address OSM VM. Then, we type http://34.95.230.233:8181/onos/ui. From there we will log in to the system, the default username is `onos` and the password is `rocks`.

![Onos ui](https://github.com/mariotlemes/intent_layer/blob/master/fig/onos-ui.png)


## Install Mininet
```
git clone https://github.com/mininet/mininet

```

```
cd mininet
git checkout -b mininet-2.3.0 2.3.0  # or whatever version you wish to install
cd ..
```

```
mininet/util/install.sh -nfv #-nfv: install Mininet, the OpenFlow reference switch, and Open vSwitch
```


### Run Mininet and PingAll
```
sudo mn --controller remote,ip=172.17.0.2 --switch ovs,protocols=OpenFlow13
```

You should see:

![mininet run](https://github.com/mariotlemes/intent_layer/blob/master/fig/mininet-run.png)

From ONOS UI, you should see the topology created, i.e., 2 hosts (h1 and h2), one switch s1 and it will connect to the ONOS controller. If hosts invisible in UI, type `h`.

The output:

![onos topology](https://github.com/mariotlemes/intent_layer/blob/master/fig/onos-topology.png)



