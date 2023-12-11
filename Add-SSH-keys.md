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

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/add-key.png)