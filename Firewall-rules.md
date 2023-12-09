1 - Permit external access to ONOS docker instance
```
gcloud compute firewall-rules create allow-onos \
    --action=allow \
    --direction=ingress \
    --source-ranges=0.0.0.0/0 \
    --target-tags=default \
    --description="Allow incoming traffic on specific port(s) for ONOS controller” \
    --rules=tcp:8181
```