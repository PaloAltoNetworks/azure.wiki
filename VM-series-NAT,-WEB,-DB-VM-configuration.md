## overview

this sample template demonstrates the use of a Palo Alto Networks virtualized firewall appliance in conjunction with a standalone NAT VM for the **untrust** interface as well as a web server and a DB server each on separate networks with the associated User Defined Routes (UDRs) to manage traffic flow.

## parameters

the following configuration parameters are configurable within the `azureDeploy.parameters.json` file.

### adminUsername



``` json
    "adminUsername": {
      "value": "<UserName for all VMs in this template, cannot be admin or root>"
    },
```

### adminPassword

``` json
    "adminPassword": {
      "value": "<Password for all VMs>"
    },
```

### userImageStorageAccountName
``` json
    "userImageStorageAccountName": {
      "value": "<your storage account name: new/existing>"
    },
```

### dnsNameForFwPublicIP

``` json
    "dnsNameForFwPublicIP": {
      "value": "<Globally unique lowercase name for VM-Series eth0 (MGMT)>"
    },
```

### dnsNameForNATPublicIP

``` json
    "dnsNameForNATPublicIP": {
      "value": "<Globally unique lowercase name for NAT VM>"
    },
```

### fwVmName

``` json
    "fwVmName": {
      "value": "<Name of VM-Series in Azure portal>"
    },
```

### fwVmSize

``` json
    "fwVmSize": {
      "value": "Standard_D3"
    },
```

### fromGatewayLogin
``` json
    "fromGatewayLogin": {
      "value": "<Your Source IP for Default NSG>"
    },
```

### IPAddressPrefix

``` json
    "IPAddressPrefix": {
      "value": "192.168"
    }
```
