### Install `ONOS` controller inside `OSM VM`.

Download the `ONOS` image

```
sudo docker pull onosproject/onos
```

Run a single instance of `ONOS`

```
sudo docker run -t -d -p 8181:8181 -p 8101:8101 -p 5005:5005 -p 830:830 --name onos onosproject/onos
```

Ensure that the container is `UP` and `RUNNING` with `sudo docker ps`:

![Result of sudo docker ps](https://github.com/mariotlemes/intent_layer/blob/master/fig/docker-ps.png)

### Configure `ONOS` from `CLI`

Connect with `SSH` to `ONOS` instance. 

```
ssh -p 8101 karaf@172.17.0.1
```
> **Note:**
The default password is `karaf`.

You will see:

![onos cli](https://github.com/mariotlemes/intent_layer/blob/master/fig/onos-cli.png)

Apps activate from `ONOS CLI`:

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

![apps](https://github.com/mariotlemes/intent_layer/blob/master/fig/apps-activated.png)


### Access `ONOS UI`

In our case, `34.95.230.233` is the `public IPv4` address `OSM VM`. Then, we visit http://34.95.230.233:8181/onos/ui. 

![Onos ui](https://github.com/mariotlemes/intent_layer/blob/master/fig/onos-ui.png)

>
> **Note**: the default username is `onos` and the password is `rocks`.


### Install `Mininet`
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


### Run `Mininet` and `PingAll`

```
sudo mn --controller remote,ip=172.17.0.2 --switch ovs,protocols=OpenFlow13
```

You should see:

![mininet run](https://github.com/mariotlemes/intent_layer/blob/master/fig/mininet-run.png)

From `ONOS UI`, you should see the topology created, i.e., 2 hosts (h1 and h2), one switch s1 and it will connect to the `ONOS` controller. 

The output:

![onos topology](https://github.com/mariotlemes/intent_layer/blob/master/fig/onos-topology.png)

>
> **Note**: If hosts invisible in UI, type `h`.

