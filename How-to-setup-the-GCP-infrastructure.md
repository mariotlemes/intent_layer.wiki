## Prerequisites

- [`gcloud`](https://cloud.google.com/sdk/docs/install?hl=pt-br#installation_instructions) on your system.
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

```

To create an OpenStack Virtual Machine, type:

```

```
