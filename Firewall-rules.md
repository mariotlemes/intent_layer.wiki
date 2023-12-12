In Google Cloud Plataform, it is necessary open ports to suitable connection.

### Allow HTTPs
To create a rule to allow `HTTPS` traffic, type in google shell:

```
gcloud compute firewall-rules create allow-https --allow tcp:443 --description "Allow HTTPS traffic"
```

### Allow HTTP
To create a rule to allow `HTTP` traffic, type in google shell:

```
gcloud compute firewall-rules create allow-https --allow tcp:443 --description "Allow HTTPS traffic"
```

### Allow ONOS
To access the ONOS UI, first it is necessary open ports in Google Cloud Plataform. Then, to create a `allow-onos` firewall rule to permit `ingress` traffic (source: `0.0.0.0/0`) on `8181/TCP`, type on google cloud shell:

```
gcloud compute firewall-rules create allow-onos \
    --action=allow \
    --direction=ingress \
    --source-ranges=0.0.0.0/0 \
    --target-tags=default \
    --description="Allow incoming traffic on specific port(s) for ONOS controller” \
    --rules=tcp:8181
```

