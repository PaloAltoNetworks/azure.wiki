Welcome to the [Palo Alto Networks](http://paloaltonetworks.com) Azure Resource Manager (ARM) Template  wiki!

Here you will find documentation for the sample ARM templates to deploy the Palo Alto Networks VM-series firewall. 

## VM-series - simple template

- [deployment topology](vm-simple-topo.md)
- [configuration parameters](vm-simple-config-params.md)

## VM-series NAT + web server + database server

- [deployment topology](vm-nat-webdb-topo.md)
- [configuration parameters](vm-nat-webdb-config-params.md)

## Standalone NAT configuration

as of this writing (13-jun, 2016) azure currently supports a single public IP address per VM.  this directory contains the elements necessary to configure a NAT-only VM to be placed in front of the **untrust** interface of the VM-series firewall.

## Additional Resources

- [ARM best practics](https://github.com/Azure/azure-quickstart-templates/blob/master/1-CONTRIBUTION-GUIDE/best-practices.md)
- [VM-series technical documentation 7.1](https://www.paloaltonetworks.com/documentation/71/virtualization)