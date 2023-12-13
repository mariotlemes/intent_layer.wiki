## Adding VIM through OSM client

In `OSM VM`, type:

```
osm vim-create --name openstack --user admin --password admin \
    --auth_url http://10.158.0.20/identity/v3 --tenant admin --account_type openstack --config='{use_floating_ip:True}
```
>Note: An `openstack-site` VIM will be add in OSM. Note that `10.158.0.20` is the IPv4 address of `Openstack VM`, and `admin` is the password configured at openstack installation.

In Open Source Mano GUI, you see the new configured VIM:

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/add-vim1.png)

To see details, click in `i button`:

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/add-vim2.png)





