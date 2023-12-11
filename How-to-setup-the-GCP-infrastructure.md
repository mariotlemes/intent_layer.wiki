We built an infrastructure based on Google Cloud Plataform (GCP).

> Note:
If you are not going to use GCP as infrastructure, you can go directly to [section 2](https://github.com/mariotlemes/intent_layer/wiki).


## Prerequisites

- [gcloud](https://cloud.google.com/sdk/docs/install?hl=pt-br#installation_instructions)
- python3

## How to setup

After install gcloud, type:

```
./google-cloud-sdk/bin/gcloud init
```

You should see:

![gcloud init](https://github.com/mariotlemes/intent_layer/blob/master/fig/google-cloud-init.png)

### Create a new project

Create a new configuration and log in with your account. As shown in figure below, `intent.mario@gmail.com` was used to log in gcloud, and then we create a new `intent-layer` project

![gcloud new project](https://github.com/mariotlemes/intent_layer/blob/master/fig/gcloud-new-project.png)

### Set up the default project using Google Shell
Access the [Google Cloud Shell](https://console.cloud.google.com/) and click on terminal icon, as shown in figure:

![gcloud shell](https://github.com/mariotlemes/intent_layer/blob/master/fig/gcloud-shell.png) 

On gcloud shell, type:

```
gcloud config set project intent-layer
```

### Create the VMs

To create an Open Source Mano (OSM) Virtual Machine, type:

```
gcloud compute instances create osm --project=intent-layer \ 
--zone=southamerica-east1-b \ 
--machine-type=e2-custom-4-15360 \
--network-interface=network-tier=PREMIUM,stack-type=IPV4_ONLY,subnet=default \
--maintenance-policy=MIGRATE --provisioning-model=STANDARD --service-account=164765573875-compute@developer.gserviceaccount.com --
scopes=https://www.googleapis.com/auth/devstorage.read_only,https://www.googleapis.com/auth/logging.write,https://www.googleapis.com/auth/monitoring.write,https://www.googleapis.com/auth/servicecontrol,https://www.googleapis.com/auth/service.management.readonly,https://www.googleapis.com/auth/trace.append \
--tags=http-server,https-server \
--create-disk=auto-delete=yes,boot=yes,device-name=osm,image=projects/ubuntu-os-cloud/global/images/ubuntu-2204-jammy-v20231201,mode=rw,size=80,type=projects/intent-layer/zones/southamerica-east1-b/diskTypes/pd-balanced --no-shielded-secure-boot --shielded-vtpm --shielded-integrity-monitoring --labels=goog-ec-src=vm_add-gcloud --reservation-affinity=any
```

The output:

![osm vm](https://github.com/mariotlemes/intent_layer/blob/master/fig/osm-vm.png)

Obs: you can personalize the zone to one closest to your location. In my case, i set `southamerica-east1-b`zone and `e2-standard-4` which provides an machine with `4vCPU` with `16GB of RAM`. The `--create-disk` options create a `80GB` hard disk with `Ubuntu 22.04 - Jammy`.

To create an OpenStack Virtual Machine, type:

```
gcloud compute instances create openstack \
    --project=intent-layer \
    --zone southamerica-east1-b
    --machine-type n1-standard-4 \
    --create-disk=auto-delete=yes,boot=yes,device-name=osm,image=projects/ubuntu-os-cloud/global/images/ubuntu-2204-jammy-v20231022,mode=rw,size=80,type=projects/intent-layer/zones/southamerica-east1-b/diskTypes/pd-balanced \

```

The output:

![openstack vm](https://github.com/mariotlemes/intent_layer/blob/master/fig/openstack-vm.png)

If success, we should see the VMs running in google cloud console:

![vms running](https://github.com/mariotlemes/intent_layer/blob/master/fig/vms-running.png)

> **Final notes**:
- `10.158.0.2` is the IPv4 address `OSM VM`. Now, you can go to [OSM installation](https://github.com/mariotlemes/intent_layer/wiki/How-to-Install-OSM).
- `10.158.0.3` is the IPv4 address `OpenStack VM`. Now, you can go to [OpenStack installation](https://github.com/mariotlemes/intent_layer/wiki/How-to-install-OpenStack).




