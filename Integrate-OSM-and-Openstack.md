## Adding VIM through OSM client

In `OSM VM`, type:

```
osm vim-create --name openstack --user admin --password admin --auth_url http://10.158.0.3/identity/v3 \
--tenant demo --account_type openstack --config='{security_groups: default, keypair: gcp-keys, use_floating_ip: True}'
```
>Note: 
- `--name`: VIM name.
- `--user`: user with privileges in OpenStack
- `--password`: key of --user
- `--auth_url`: URL authentication at OpenStack
- `--tenant`: project in OpenStack that VMs will be created.
- `--account_type`: type of account. 
- `--config`: additional parameters. When true a management interface of a VNFD is automatically asigned a floating_ip -if possible.

In Open Source Mano GUI, you see the new configured VIM:

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/vim-1.png)

To see details, click in `i button`:

![](https://github.com/mariotlemes/intent_layer/blob/master/fig/vim-2.png)





