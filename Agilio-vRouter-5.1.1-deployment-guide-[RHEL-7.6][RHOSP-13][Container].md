# Introduction

This guide details the procedure of deploying accelerated vRouter computes.

# Requirements

- https://github.com/Juniper/contrail-tripleo-heat-templates/tree/stable/queens (Juniper's RHOSP 13 deployment guide)
- Computes(to be accelerated) equipped with Netronome Agilio CX SmartNIC (https://www.netronome.com/products/agilio-cx/)
- Agilio heat-templates (provided by Netronome)
- Agilio container images (provided by Netronome)

# Deployment

The deployment procedure for an accelerated cluster is the same as for deploying a standard vRouter cluster, however with the delta being the following specifications:
- Use the Agilio heat-templates provided by Netronome instead of the ones on the contrail repo
*NOTE The Agilio templates are based on Juniper's vanilla templates, therefore the configuration of network parameters etc can be found at the same locations

Juniper's RHOSP 13 deployment guide can be found here:
https://github.com/Juniper/contrail-tripleo-heat-templates/tree/stable/queens





