### General description

* After running the main file (i.e., python3 src/main.py), a database file called `system.db` will be created in the main project folder. To simulate a new intent, you must click on `new intent` at GUI. This PoC only considers the intent name and the number of virtual functions to be instantiated as a customization option. After including a new intent, the vertical can see the list of intents created using the button `list of intents`. The intent list shows the name of the intent, the number of virtual functions and the status (started, instantiated and deployed). xx

* Similar to the reference [](article), every slice is composed at minimum of 1 Virtual Functions (VF) which requires 2vCPU, 2572MB of RAM and 20GB of storage and others N VFs (N corresponds to the number of virtual functions specified in intent's GUI) which requires 1vCPU, 512 MB of RAM and 10 GB of storage. For testing purposes, when the intent is submitted, the intent translation is triggered. 

* `Intent Engine` extracts the request from a vertical through the data in database and transform the intent into a intermediate representation called Network Intent LanguagE (NILE) . The `Intent Translator` module receives the intent expressed in NILE and extracts the name and the required number of VFs. The intent is then mapped to a set of descriptors, namely i) Virtual Network Function Descriptors (VNFDs), which define the behavior of each VF, and ii) one NSD, which defines how the VFs are connected in the network provided in the slice. 

* Once the descriptors are correctly associated to the vertical's intent, the `OSM Handler` module (osm_handler.py) interacts with Open Source Mano (OSM) via its REST API to onboard the descriptors and deploy the Network Slice (NS) Instance. First, all NS, VNFd, and NSd are deleted from OSM. After, according to result of mapping between intent and descriptors, the VNFd and NSd are onboarded into OSM. Then, the instance is created and initiated. The OSM processes the NS and if no errors are found, the slice instance is created. This finalizes the deployment process, which does not require any technical expertise or manual intervention from the vertical.

### Installation

#### Clonning and installing necessary packages

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/installation.png)

#### Output installation:

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/output-installation.png)

### Running main application

#### Home
![](https://github.com/mariotlemes/intent_layer/blob/master/fig/home-intent-GUI.png)

#### List of Intents
![](https://github.com/mariotlemes/intent_layer/blob/master/fig/list-of-intents-GUI.png)

#### About
![](https://github.com/mariotlemes/intent_layer/blob/master/fig/about-GUI.png)


### Demonstration

#### 1. Submit intent
![](https://github.com/mariotlemes/intent_layer/blob/master/fig/submit-intent.png)

#### 2. Translation intent
![](https://github.com/mariotlemes/intent_layer/blob/master/fig/translation-intent.png) 

#### 3. Onboarding and Instantiation 
* a. Cleanning OSM

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/cleanning-environment.png) 

* b. Onboarding descriptors - VNF and NS

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/onboarding-descriptor.png) 

* c. Creation and instantiation network service instance

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/ns-create-instantiate-process.png) 

* d. Time results

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/onboarding-instantiation-time.png) 


### Verification 

#### 1. OSM - VNFd descriptors

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/vnfd-package.png) 

#### 2. OSM - NS descriptor

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/nsd-package.png) 

#### 3. NS instance

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/ns-instance.png) 

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/ns-instance-detail.png) 

#### 4. OpenStack instances

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/openstack-instances.png) 

#### 5. OpenStack network topology

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/openstack-network-topology.png) 


### Connectivity tests

####  1. SSH to OpenStack VM

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/ssh-vm-openstack.png) 


#### 2. Ping between OpenStack VM and VNF instances

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/ping-vnf.png) 


#### 3. SSH to VNF instance
![](https://github.com/mariotlemes/intent_layer/blob/master/fig/ssh-vnf.png) 


#### 4. Ping between VNF instances.
![](https://github.com/mariotlemes/intent_layer/blob/master/fig/ping-inter-vnfs.png) 















