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

### Create Virtual Machines (VMs)

To create an `Open Source Mano (OSM) VM`, type:

```
gcloud compute instances create onos --project=intent-layer --zone=southamerica-east1-b --machine-type=e2-custom-4-16384 --network-interface=network-tier=PREMIUM,stack-type=IPV4_ONLY,subnet=default --maintenance-policy=MIGRATE --provisioning-model=STANDARD --service-account=776464992504-compute@developer.gserviceaccount.com --scopes=https://www.googleapis.com/auth/devstorage.read_only,https://www.googleapis.com/auth/logging.write,https://www.googleapis.com/auth/monitoring.write,https://www.googleapis.com/auth/servicecontrol,https://www.googleapis.com/auth/service.management.readonly,https://www.googleapis.com/auth/trace.append --tags=http-server,https-server --create-disk=auto-delete=yes,boot=yes,device-name=onos,image=projects/ubuntu-os-cloud/global/images/ubuntu-2204-jammy-v20231201,mode=rw,size=80,type=projects/intent-layer/zones/southamerica-east1-b/diskTypes/pd-balanced --no-shielded-secure-boot --shielded-vtpm --shielded-integrity-monitoring --labels=goog-ec-src=vm_add-gcloud --reservation-affinity=any
```

>Note: you can personalize the zone to one closest to your location. In my case, i set `southamerica-east1-b`zone and a custom  machine `e2-standard-4` which provides `4vCPU` and `16GB of RAM`. The `--create-disk` options create a `80GB` disk with OS `Ubuntu 22.04 - Jammy`.

To create an `OpenStack VM`, type:

```
gcloud compute instances create openstack --project=intent-layer --zone=southamerica-east1-b --machine-type=custom-4-16384 --network-interface=network-tier=PREMIUM,stack-type=IPV4_ONLY,subnet=default --maintenance-policy=MIGRATE --provisioning-model=STANDARD --service-account=776464992504-compute@developer.gserviceaccount.com --scopes=https://www.googleapis.com/auth/devstorage.read_only,https://www.googleapis.com/auth/logging.write,https://www.googleapis.com/auth/monitoring.write,https://www.googleapis.com/auth/servicecontrol,https://www.googleapis.com/auth/service.management.readonly,https://www.googleapis.com/auth/trace.append --tags=http-server,https-server --create-disk=auto-delete=yes,boot=yes,device-name=openstack,image=projects/ubuntu-os-cloud/global/images/ubuntu-2204-jammy-v20231201,mode=rw,size=80,type=projects/intent-layer/zones/southamerica-east1-b/diskTypes/pd-balanced --no-shielded-secure-boot --shielded-vtpm --shielded-integrity-monitoring --labels=goog-ec-src=vm_add-gcloud --reservation-affinity=any
```
>Note: you can personalize the zone to one closest to your location. In my case, i set `southamerica-east1-b`zone and a custom  machine `e2-standard-4` which provides `4vCPU` and `16GB of RAM`. The `--create-disk` options create a `80GB` disk with OS `Ubuntu 22.04 - Jammy`. It is important to create these VM in same zone of OSM VM.

If success, we should see the VMs running in google cloud console:

![vms running](https://github.com/mariotlemes/intent_layer/blob/master/fig/vms-running.png)

> **Final notes**:
- `10.158.0.2` and `34.151.241.22` are the private/public IPv4 address of `OSM VM`.  Now, you can go to [OSM installation](https://github.com/mariotlemes/intent_layer/wiki/How-to-Install-OSM).
- `10.158.0.3` and `35.247.229.184` are the private/public IPv4 address of `OpenStack VM`. Now, you can go to [OpenStack installation](https://github.com/mariotlemes/intent_layer/wiki/How-to-install-OpenStack).
- The public and private addresses of VMs may be different depending on the VM creation zone. You should be able to identify these addresses in the Google Cloud Console.




