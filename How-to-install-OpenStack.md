We used [DevStack](https://docs.openstack.org/devstack/latest/) to quickly bring up a complete OpenStack environment.

### Prerequisites
RECOMMENDED: 4 CPUs, 16 GB RAM, 80GB disk and a single interface with Internet access.
We created a similar Virtual Machine in Google Cloud Plataform. Details can be found [here](https://github.com/mariotlemes/intent_layer/wiki/How-to-setup-the-GCP-infrastructure#create-the-vms).

### Add stack user
```
sudo useradd -s /bin/bash -d /opt/stack -m stack
```

### Ensure the correct permission

```
sudo chmod +x /opt/stack
```

### Ensure the correct privileges

```
echo "stack ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/stack
sudo -u stack -i
```


