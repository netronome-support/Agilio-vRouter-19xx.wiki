# Introduction

This guide details the procedure of deploying accelerated vRouter computes.

# Requirements

- Computes(to be accelerated) equipped with Netronome Agilio CX SmartNIC (https://www.netronome.com/products/agilio-cx/)
- Agilio heat-template plugin (provided by Netronome)

# Deployment
## Step 1 - Prepare cluster for deployment
Follow Juniper's RHOSP 13 deployment guide (https://github.com/Juniper/contrail-tripleo-heat-templates/tree/stable/queens) up to the point of "deploy the stack" without kicking of a deployment.

## Step 2 - Configure Agilio plugin
- Extract the Agilio plugin archive and copy the "agilio-plugin" folder into the triple tripleo-heat-templates directory
- Navigate to the agilio-plugin directory
- Open and modify agilio-env.yaml to suit your environment
```Note - Reserve at least 1375 * 2M hugepages for virtio-forwarder```
- Add Docker Hub credentials to *agilio_post.sh*

## Step 3 - Deploy cluster
An example of a working deployment script can be found deploy_rhosp.sh







