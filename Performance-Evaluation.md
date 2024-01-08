### General description
We perform two tests for performance evaluation of intent layer. The first one considers the impact of execution time of intent framework elements (`translating`, `onboarding` and `instantiation`) and the second considers the impact of number of virtual virtual functions to be instantiated.

#### Hardware used in tests

- OSM/OpenStack (Google Cloud Plataform):
    - CPU: 4vCPU AMD64;
    - RAM: 16GB;
    - Hard drive: 500GB;
    - OS GNU/Linux Ubuntu 22.04.

- Local Machine:
    - CPU: 8vCPU M1 ARM64;
    - RAM: 16GB;
    - Hard drive: 500GB;
    - Mac OS Sonoma 14.2.1.


#### Execution time 
We first consider the `overall slice intent instantiation time`, measured as the time from when a vertical requests an intent to the time when network instance is created in OSM. In this test, we fixed the number of virtual functions to 2. Then, we perform 10 runs of experiment and show the average time. Results show that the main component of the overall execution is due to `instantiation` time at OSM (around 93% of overall time), while the remaining time is for `onboarding` descriptors (around 6% of overall time). The `translation` time of the intent is negligible (less than 0,5s).


![](https://github.com/mariotlemes/intent_layer/blob/master/plot/execution-time.png)

#### Impact of number of Virtual Network Functions (VNFs)

The impact of number of VNFs is linear. We have generated 5 different NSDs characterized by an increasing number of VFs, ranging from
2 to 6. For each case, 10 iterations have been performed and then the average value of the overall slice instantiation time has
been evaluated.Results show that as the number of VFs increases, the overall instantiation time linearly increases. This is mainly due to the characteristics of the OSM which handles the creation and the configuration of the VNFDs that constitute the
NSD sequentially following the order of their appearance in the descriptor.

![](https://github.com/mariotlemes/intent_layer/blob/master/plot/instantiation-time.png) 

