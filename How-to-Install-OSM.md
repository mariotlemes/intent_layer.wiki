### Prerequisites

- RECOMMENDED: 4 CPUs, 16 GB RAM, 80GB disk and a single interface with Internet access.

> **Note**:
We created a similar Virtual Machine in Google Cloud Plataform. Details can be found [here](https://github.com/mariotlemes/intent_layer/wiki/How-to-setup-the-GCP-infrastructure#create-the-vms).

### Starting `OSM VM`
On google shell, type:

```
gcloud compute instances start osm
```

### Connect to `OSM VM` using `SSH` 
On google shell, type:
```
gcloud compute ssh --zone "southamerica-east1-b" "osm" --project "intent-layer"
```
### Installing `OSM`

On `OSM machine` to install `Release 15`, type:

```
wget http://osm-download.etsi.org/ftp/osm-15.0-fifteen/install_osm.sh
chmod +x install_osm.sh
./install_osm.sh -R ReleaseFIFTEEN-daily -t releasefifteen-daily -r testing -y
```

### Verify the installation

Type to get all nodes:

```
kubectl get all -n osm
````
You should see:

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/kubectl.png)

### Accessing the `OSM` GUI.

To access OSM dashboard, use the OSM public IPv4 address. In this case, [http://35.199.94.95/login](http://35.199.94.95/login) will open OSM in a browser.

![OSM UI](https://github.com/mariotlemes/intent_layer/blob/master/fig/osm-dash.png)

>Note: The default credentials are admin/admin.

After login, you should see:

![OSM home](https://github.com/mariotlemes/intent_layer/blob/master/fig/osm-dash-after-login.png)





