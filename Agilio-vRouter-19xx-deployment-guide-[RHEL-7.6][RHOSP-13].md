# Introduction

This guide details the procedure of deploying accelerated vRouter computes.

# Requirements

- https://github.com/Juniper/contrail-tripleo-heat-templates/tree/stable/queens (Juniper's RHOSP 13 deployment guide)
- Computes(to be accelerated) equipped with Netronome Agilio CX SmartNIC (https://www.netronome.com/products/agilio-cx/)
- Agilio heat-templates (provided by Netronome)
- Agilio container images (provided by Netronome)

# Deployment

The deployment procedure for an accelerated cluster is the *same* as for deploying a standard vRouter cluster(Juniper's RHOSP 13 deployment guide can be found here:
https://github.com/Juniper/contrail-tripleo-heat-templates/tree/stable/queens), however with the *delta* being the following specifications:
- Use the Agilio heat-templates provided by Netronome *instead* of the ones in the contrail repo

1 - Specify contrail environment variables as previously in *tripleo-heat-templates/environments/contrail/contrail-services.yaml*

2 - Specify additional environment variables in *tripleo-heat-templates/agilio/agilio-env.yaml*

3 - Add Docker Hub credentials to *tripleo-heat-templates/agilio/agilio_post.sh*

4 - An example of a working deployment cmd can be found at tripleo-heat-templates/deploy_rhosp.sh







