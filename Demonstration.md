### General description

* After running the main file (i.e., `python3 src/main.py`), a database file called `system.db` will be created in the main project folder to store intents. To simulate a new intent request by vertical, you must click on `new intent` at GUI. This PoC is basic and only considers the intent name and the number of virtual functions to be instantiated as a customization option. After including a new intent data, the vertical can see the list of intents created using the button `list of intents`. The intent list shows the name of the intent, the number of virtual functions and the status (started, instantiated and deployed).

* Similar to the [work](https://dl.acm.org/doi/abs/10.1016/j.future.2022.12.033), every slice is composed at minimum of 1 Virtual Functions (VF), called VNF-SDN based, which requires 2vCPU, 2572MB of RAM and 20GB of storage and others N VFs (N corresponds to the number of virtual functions specified in intent's GUI by vertical) which requires each one 1vCPU, 512 MB of RAM and 10 GB of storage. For testing purposes, when the intent is submitted, the intent translation is triggered. 

* `Intent Engine` module extracts the request from a vertical through database and transforms the intent into a intermediate representation called Network Intent LanguagE (NILE) . The `Intent Translator` module receives the intent expressed in NILE and extracts the name and the required number of VFs. The intent is then mapped to a set of descriptors, namely i) Virtual Network Function Descriptors (VNFDs), which define the behavior of each VF, and ii) one NSD, which defines how the VFs are connected in the network provided in the slice. 

* Once the descriptors are correctly associated to the vertical's intent, the `OSM Handler` module (osm_handler.py) interacts with OSM via its REST API to onboard the descriptors and deploy the Network Slice (NS) Instance. First, all NS, VNFd, and NSd are deleted from OSM. After, according to result of mapping between intent and descriptors, the VNFds and NSd are loaded into OSM. Then, the NS is created and initiated. The OSM processes the NS and if no errors are found, the slice instance is created at OpenStack. This finalizes the deployment process, which does not require any technical expertise or manual intervention from the vertical.

### Installation

#### **1.** Clonning and installing necessary packages

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/installation.png)

#### **2.** Output installation:

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/output-installation.png)

### Running main application

#### **1.** Home
![](https://github.com/mariotlemes/intent_layer/blob/master/fig/home-intent-GUI.png)

#### **2.** List of Intents
![](https://github.com/mariotlemes/intent_layer/blob/master/fig/list-of-intents-GUI.png)

#### **3.** About
![](https://github.com/mariotlemes/intent_layer/blob/master/fig/about-GUI.png)


### Demonstration

#### **1.** Submit intent
![](https://github.com/mariotlemes/intent_layer/blob/master/fig/submit-intent.png)

#### **2.** Translation intent
![](https://github.com/mariotlemes/intent_layer/blob/master/fig/translation-intent.png) 

#### **3.** Onboarding and Instantiation 
* _a._ Cleanning OSM

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/cleanning-environment.png) 

* _b._ Onboarding descriptors - VNF and NS

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/onboarding-descriptor.png) 

* _c._ Creation and instantiation network service instance

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/ns-create-instantiate-process.png) 

* _d._ Time results

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/onboarding-instantiation-time.png) 

### Checking 

#### **1.** OSM
 
* _a._ Onboarded VNFd descriptors

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/vnfd-package.png) 

* _b._ Onboarded NS descriptor

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/nsd-package.png) 

#### **2.** NS instance

* _a._ Status

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/ns-instance.png) 

* _b._ Details

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/ns-instance-detail.png) 

#### **3.** OpenStack 

* _a._ Created instances

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/openstack-instances.png) 

* _b._ Network topology

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/openstack-network-topology.png) 


### Connectivity tests

####  **1.** SSH to OpenStack VM

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/ssh-vm-openstack.png) 


#### **2.** Communication between OpenStack VM and VNF instances
![](https://github.com/mariotlemes/intent_layer/blob/master/fig/ping-vnf.png) 


#### **3.** SSH to VNF instance
![](https://github.com/mariotlemes/intent_layer/blob/master/fig/ssh-vnf.png) 


#### **4.** Communication between VNFs
![](https://github.com/mariotlemes/intent_layer/blob/master/fig/ping-inter-vnfs.png) 








