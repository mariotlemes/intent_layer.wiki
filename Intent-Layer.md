##  Architecture

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/experimental-setup.png)

## Intent layer components workflow

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/POC-basic.png)


   ```mermaid
   sequenceDiagram
       participant Vertical
       participant Intent Engine
       participant Intent Translator
       participant OSM
       participant OpenStack
       participant VMs
       Vertical->>Intent Engine: **2)** parse intent
       Intent Engine->>Intent Translator: **3)** transform intent to NILE
       Intent Translator->>OSM: **4)** Mapping in suitable format, e.g., VNFDs and NSDs
       OSM->>OpenStack: **5)** Upload images and creates network
       OpenStack->>VMs: **6)** Create instances



     
   ```

## Features description
All features are described [here](https://github.com/mariotlemes/intent_layer/blob/master/CHANGELOG.MD).

## Installing

**1)** Install python3-venv, git and qttools:
```
sudo apt install python3-venv -y
sudo apt install git -y
sudo apt install qttools5-dev-tools -y
```

**2)** Clone the repository:

```
cd ~ && git clone https://github.com/mariotlemes/intent_layer.git
```

**3)** Export the os environment IP_ADDRESS_OSM, where **A.B.C.D** represents the IPv4 address for OSM (Open
Source Mano):
```
export IP_ADDRESS_OSM="A.B.C.D"
```

**4)** Install requirements.txt:
```
cd ~/intent_layer
```

```
python3 -m venv .venv
```

```
source .venv/bin/activate
```

```
pip install --upgrade pip
```

```
pip3 install -r requirements.txt
```

## Running

**1)** intent-GUI:

```
python3 ~/intent_layer/intentgui.py
```