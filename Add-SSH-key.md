### Create SSH keys in local machine

```
ssh-keygen -t rsa -b 2048 -f ~/.ssh/gcp-keys -C mariotl
```

>Note: a pair public/private ssh `gcp-keys` is created in ~/.ssh. The user `mariotl` is used to perfom `SSH operation`

### Show public key

```
cat ~/.ssh/gcp-keys.pub
```

The output

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/public-key.png)

### Upload the key in GCP
Go to GCP console. In menu bar, search `configuration` and `metadata`. Go to `SSH keys` and `paste` the public key content.

The output:

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/ssh-keys.png)

### Access `VM` using `SSH`
To perform `SSH` to `VM`, use the `public IPv4 address` and type (adjust):

```
sudo ssh -i ~/.ssh/gcp-keys mariotl@IP_ADDRESS_OSM
```
>Note: `gcp-keys` is a private SSH key. `mariotl` is the user and `IP_ADDRESS_OSM` is the public IPv4 address. 
Adjust the data according to your needs.