# Azure Marketplace Solution Template - Application Gateway with Ubuntu VM

This repository contains an Azure Marketplace **Solution Template** plan package that deploys a complete web application infrastructure with Application Gateway v2, optional WAF protection, and an Ubuntu Linux VM with flexible configuration options.

## Overview

This solution template provisions the following Azure resources:

* **User-Assigned Managed Identity** (always created) for Application Gateway to access Key Vault (when HTTPS is enabled)
* **Key Vault** (conditionally created when HTTPS is enabled) for secure certificate storage
* **Virtual Network** with two subnets:
  * `appgw-subnet` (10.10.0.0/24) - for Application Gateway
  * `vm-subnet` (10.10.1.0/24) - for the virtual machine
* **Application Gateway v2** with:
  * **Flexible protocol**: HTTP (port 80, default) or HTTPS (port 443) - your choice
  * **Optional TLS termination** using Key Vault certificate (when HTTPS enabled)
  * **Backend port mapping**: Maps frontend port 80/443 to backend port 18789
  * Autoscaling (configurable min/max capacity)
  * Optional WAF protection (OWASP 3.2)
  * Health probe monitoring on port 18789
* **Ubuntu VM** with:
  * **Flexible image source**: Azure Marketplace (default) or Azure Compute Gallery
  * SSH key and password authentication (default password: <YOUR_SECURE_PASSWORD>)
  * OpenClaw automatically installed via Custom Script Extension
  * Application listens on port 18789
  * Public IP address for direct access and troubleshooting
* **Network Security Group** with rules for SSH (22), application port (18789), and troubleshooting
* **Public IP Addresses** (Standard SKU):
  * Application Gateway public IP
  * VM public IP (for troubleshooting)
* **Conditional WAF Policy** when enabled

All resources use unique naming with random suffixes to avoid naming conflicts.

## Architecture

```
Internet
    ↓
[Public IP - Application Gateway]
    ↓
[Application Gateway v2 - HTTP:80 or HTTPS:443]
    ├─ User-Assigned Managed Identity (always created)
    ├─ TLS Certificate (optional - from Key Vault when HTTPS enabled)
    ├─ Optional WAF Policy (OWASP 3.2)
    └─ Backend Pool → [Ubuntu VM:18789]
         ↓
    [VNet: 10.10.0.0/16]
         ├─ appgw-subnet: 10.10.0.0/24
         └─ vm-subnet: 10.10.1.0/24
              ↓
         [Ubuntu VM]
              ├─ Marketplace Image (default)
              └─ OR Azure Compute Gallery Image
                   ├─ OpenClaw (auto-installed)
                   └─ Listening on port 18789

[Key Vault - kv-<unique>] ← Managed Identity has Get Secret access (when HTTPS enabled)
    └─ TLS Certificate Secret (when HTTPS enabled)
```

## Package Contents

* **mainTemplate.json** - ARM template defining all resources
* **createUiDefinition.json** - Azure Portal UI for parameter collection
* **README.md** - This documentation file

## Prerequisites

### Optional: TLS Certificate (for HTTPS mode)

**HTTPS is optional** - the template defaults to HTTP mode. If you want to use HTTPS, prepare a valid PFX certificate file. You can:

* Use an existing certificate from your certificate authority
* Generate a self-signed certificate for testing:

```bash
# Generate a self-signed certificate (for testing only)
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes
openssl pkcs12 -export -out certificate.pfx -inkey key.pem -in cert.pem
```

**Note**: When using HTTP mode (default), no certificate is needed and Key Vault will not be created.

### Optional: Azure Compute Gallery

If you want to use a custom VM image:

* Create an Azure Compute Gallery
* Add an image definition
* Upload or create an image version
* Note the gallery name, image name, version, and resource group

### Base64 Encode the Certificate (for CLI deployment with HTTPS)

If deploying via Azure CLI with HTTPS enabled, encode your certificate:

```bash
# On macOS/Linux
base64 -i certificate.pfx -o certificate.txt

# On Windows (PowerShell)
[Convert]::ToBase64String([IO.File]::ReadAllBytes("certificate.pfx")) | Out-File certificate.txt
```

**Note**: 
- When deploying through Azure Portal, you can upload the PFX file directly through the UI - no manual encoding needed!
- HTTPS/TLS is **optional** - you can deploy with HTTP only (default) if you don't need HTTPS.
- HTTP mode does not require a certificate and will not create Key Vault or Managed Identity (though identity is still created for future use).

## Deployment

### Option 1: Deploy via Azure Portal

1. Package the template files:
   ```Shell
   zip solution-template.zip mainTemplate.json createUiDefinition.json
   ```

2. Upload to Partner Center as a Solution Template plan

3. Users can deploy from Azure Marketplace

### Option 2: Deploy Directly (Testing)

**Important**: For CLI deployment with HTTPS, you need to base64-encode your certificate first (see Prerequisites section). For HTTP mode, no certificate is needed.

#### HTTP Mode (Default - No Certificate Required)

Create a parameters file `parameters-http.json`:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentParameters.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "vmName": {
      "value": "ubuntu-vm"
    },
    "vmSize": {
      "value": "Standard_D2s_v5"
    },
    "adminUsername": {
      "value": "azureuser"
    },
    "sshPublicKey": {
      "value": "ssh-rsa AAAAB3NzaC1yc2E..."
    },
    "appGwName": {
      "value": "appgw-solution"
    },
    "enableWaf": {
      "value": false
    },
    "wafMode": {
      "value": "Detection"
    },
    "minCapacity": {
      "value": 1
    },
    "maxCapacity": {
      "value": 3
    },
    "enableHttps": {
      "value": false
    },
    "certificateData": {
      "value": ""
    },
    "certificatePassword": {
      "value": ""
    },
    "computeGalleryName": {
      "value": ""
    },
    "computeGalleryImageName": {
      "value": ""
    },
    "computeGalleryImageVersion": {
      "value": "latest"
    },
    "computeGalleryResourceGroup": {
      "value": ""
    }
  }
}
```

#### HTTPS Mode (Requires Certificate)

For HTTPS deployment, set `enableHttps` to `true` and provide certificate data:

```json
{
  "enableHttps": {
    "value": true
  },
  "certificateData": {
    "value": "BASE64_ENCODED_PFX_CERTIFICATE_HERE"
  },
  "certificatePassword": {
    "value": "YOUR_CERT_PASSWORD_IF_ANY"
  }
}
```

Deploy using Azure CLI:

```Shell
# Create resource group
az group create --name solution-template-rg --location eastasia

# Deploy the template with your base64-encoded certificate
az deployment group create \
  --resource-group solution-template-rg \
  --template-file mainTemplate.json \
  --parameters @parameters.json

# Or deploy with inline certificate parameter
CERT_DATA=$(base64 -i certificate.pfx)
az deployment group create \
  --resource-group solution-template-rg \
  --template-file mainTemplate.json \
  --parameters @parameters.json \
  --parameters certificateData="$CERT_DATA"
```

**What Gets Created:**
- Key Vault with unique name: `kv-<uniqueString>`
- Managed Identity: `id-appgw-<uniqueString>`
- All networking resources (VNet, subnets, NSG, Public IP)
- Application Gateway with TLS configured
- Ubuntu VM ready to serve traffic

### Option 3: Test UI Definition

Test the createUiDefinition.json in the Azure Portal sandbox:

```Shell
# Open the UI definition test portal
open "https://portal.azure.com/#blade/Microsoft_Azure_CreateUIDef/SandboxBlade"
```

Then paste the contents of `createUiDefinition.json`.


**UI Steps:**
1. **Basics**: VM name, admin username, SSH public key
2. **VM Configuration**: VM size, image source (Marketplace or Compute Gallery)
3. **Application Gateway**: Gateway name, WAF settings, autoscale capacity
4. **TLS Configuration (Optional)**: Enable/disable HTTPS, upload PFX certificate if enabled

**Port Configuration:**
- Application Gateway frontend: Port 80 (HTTP) or Port 443 (HTTPS)
- Backend VM application: Port 18789
- Traffic flow: Internet → AppGw (80 or 443) → VM (18789)
## Parameters

| Parameter                       | Type         | Default                  | Description                                                |
| ------------------------------- | ------------ | ------------------------ | ---------------------------------------------------------- |
| `location`                      | string       | resourceGroup().location | Azure region for resources                                 |
| `vmName`                        | string       | -                        | Name of the Ubuntu VM                                      |
| `vmSize`                        | string       | Standard\_D2s\_v5        | VM size                                                    |
| `adminUsername`                 | string       | -                        | Admin username for SSH                                     |
| `sshPublicKey`                  | string       | -                        | SSH public key for authentication                          |
| `appGwName`                     | string       | -                        | Application Gateway name                                   |
| `enableWaf`                     | bool         | true                     | Enable WAF protection                                      |
| `wafMode`                       | string       | Prevention               | WAF mode (Detection/Prevention)                            |
| `minCapacity`                   | int          | 1                        | Minimum autoscale instances (1-10)                         |
| `maxCapacity`                   | int          | 3                        | Maximum autoscale instances (1-100)                        |
| `enableHttps`                   | bool         | false                    | Enable HTTPS with TLS certificate (false = HTTP only)      |
| `certificateData`               | securestring | "" (empty)               | Base64-encoded PFX certificate (required if enableHttps)   |
| `certificatePassword`           | securestring | "" (empty)               | Password for the PFX certificate                           |
| `computeGalleryName`            | string       | "" (empty)               | Azure Compute Gallery name (empty = use marketplace image) |
| `computeGalleryImageName`       | string       | "" (empty)               | Image definition name in the gallery                       |
| `computeGalleryImageVersion`    | string       | "latest"                 | Image version in the gallery                               |
| `computeGalleryResourceGroup`   | string       | resourceGroup().name     | Resource group containing the gallery                      |
| `adminPassword`       | securestring | <YOUR_SECURE_PASSWORD>          | Admin password for VM (enables password auth)   |

## Outputs

| Output                       | Type   | Description                                              |
| ---------------------------- | ------ | -------------------------------------------------------- |
| `appGatewayPublicIp`         | string | Public IP address of the Application Gateway             |
| `vmPrivateIp`                | string | Private IP address of the VM                             |
| `vmPublicIp`                 | string | Public IP address of the VM (for troubleshooting)        |
| `keyVaultName`               | string | Name of the auto-created Key Vault                       |
| `managedIdentityName`        | string | Name of the auto-created managed identity                |
| `managedIdentityPrincipalId` | string | Principal ID of the managed identity (for RBAC/policies) |

## Post-Deployment

### 1. Access the Application Gateway

After successful deployment, you'll have a fully configured infrastructure. Here's how to verify and use it:

```Shell
# Get the public IP
APP_GW_IP=$(az deployment group show \
  --resource-group solution-template-rg \
  --name <deployment-name> \
  --query properties.outputs.appGatewayPublicIp.value -o tsv)

echo "Application Gateway URL: https://$APP_GW_IP"
```

### 2. SSH to the VM

The VM has a public IP address for direct access and troubleshooting:

```Shell
# Get the VM public IP
VM_PUBLIC_IP=$(az deployment group show \
  --resource-group solution-template-rg \
  --name <deployment-name> \
  --query properties.outputs.vmPublicIp.value -o tsv)

# SSH directly to the VM using SSH key
ssh azureuser@$VM_PUBLIC_IP

# Or SSH using password authentication (default: <YOUR_SECURE_PASSWORD>)
ssh azureuser@$VM_PUBLIC_IP
# Enter password when prompted: <YOUR_SECURE_PASSWORD>
```

**Authentication Methods:**
- **SSH Key**: Primary authentication method (recommended)
- **Password**: Default password is `<YOUR_SECURE_PASSWORD>` (change after first login)
- **Username**: `azureuser` (or custom username from parameters)

### 3. Verify OpenClaw Installation

The VM automatically installs OpenClaw using the Custom Script Extension on deployment. The installation runs:
```Shell
curl -fsSL https://openclaw.ai/install.sh | bash
```

To verify the installation:

```Shell
# SSH to the VM
ssh azureuser@$VM_PUBLIC_IP

# Check OpenClaw installation status
sudo systemctl status openclaw

# View installation logs
sudo journalctl -u openclaw -n 50

# Check Custom Script Extension logs
sudo cat /var/log/azure/custom-script/handler.log

# Test OpenClaw directly on the VM
curl http://localhost:80

# Test OpenClaw via the VM's public IP
curl http://$VM_PUBLIC_IP:80
```

**Direct Access for Troubleshooting:**
The VM has ports 80 and 443 open to the Internet for troubleshooting:

```Shell
# Access OpenClaw directly via HTTP
open http://$VM_PUBLIC_IP

# Or using curl
curl http://$VM_PUBLIC_IP
```

The Application Gateway health probe will detect the backend as healthy once the OpenClaw service is fully started and responding on port 80.

## Testing & Validation

### 4. Verify Key Vault and Managed Identity

```Shell
# Get all deployment outputs
az deployment group show \
  --resource-group solution-template-rg \
  --name <deployment-name> \
  --query properties.outputs

# View the auto-created Key Vault
KV_NAME=$(az deployment group show \
  --resource-group solution-template-rg \
  --name <deployment-name> \
  --query properties.outputs.keyVaultName.value -o tsv)

az keyvault show --name $KV_NAME

# View the certificate in Key Vault
az keyvault secret list --vault-name $KV_NAME
```

### Validate Template Syntax

```Shell
az deployment group validate \
  --resource-group solution-template-rg \
  --template-file mainTemplate.json \
  --parameters @parameters.json
```

### Test with ARM-TTK

Install and run the [ARM Template Test Toolkit](https://github.com/Azure/arm-ttk):

```PowerShell
Import-Module .\arm-ttk.psd1
Test-AzTemplate -TemplatePath .
```

### Check Application Gateway Backend Health

```Shell
az network application-gateway show-backend-health \
  --resource-group solution-template-rg \
  --name appgw-solution
```

## Marketplace Publishing

### 1. Create the Package

```Shell
zip solution-template.zip mainTemplate.json createUiDefinition.json
```

### 2. Upload to Partner Center

1. Log in to [Partner Center](https://partner.microsoft.com/dashboard)
2. Navigate to your Azure Application offer
3. Create or edit a Solution Template plan
4. Upload `solution-template.zip`
5. Complete certification requirements
6. Publish

### 3. Certification Checklist

* ✅ ARM template passes ARM-TTK validation
* ✅ createUiDefinition.json tested in sandbox
* ✅ All required parameters have descriptions
* ✅ Template deploys successfully in test subscription
* ✅ Resources are properly tagged and documented
* ✅ No hardcoded credentials or secrets

## Customization

## How It Works

### Automated Infrastructure Setup

When you deploy this solution template:

1. **Unique Resources Created**: A unique suffix is generated using `uniqueString()` based on your resource group and deployment
2. **Protocol Selection**: Choose HTTP or HTTPS mode during deployment
3. **Image Source**: Select between Azure Marketplace (Ubuntu 22.04 LTS) or Azure Compute Gallery custom image
4. **Networking**: VNet, subnets, NSG, and Public IPs are created
5. **VM Deployment**: VM is deployed with selected image and added to the Application Gateway backend pool
6. **Application Gateway**: Configured with appropriate listener (HTTP on port 80 or HTTPS on port 443)
7. **Backend Mapping**: Frontend traffic (port 80 or 443) is routed to backend port 18789 on the VM
8. **If HTTPS Enabled**:
   - Managed Identity: A user-assigned managed identity is created
   - Key Vault: A new Key Vault is provisioned with the unique name `kv-<suffix>`
   - Certificate Upload: Your PFX certificate is securely uploaded to Key Vault as a secret
   - Access Policy: The managed identity is granted "Get Secret" permission on the Key Vault
   - TLS Termination: Application Gateway retrieves and uses the certificate from Key Vault

### Deployment Modes

#### HTTP Mode (Default)
- No TLS certificate required
- Application Gateway listens on port 80
- Simple deployment for development and testing
- Backend traffic to VM port 18789

#### HTTPS Mode
- Requires TLS certificate (PFX format)
- Application Gateway listens on port 443
- Key Vault and Managed Identity automatically created
- Secure production deployment
- Backend traffic to VM port 18789

### VM Image Options

#### Azure Marketplace (Default)
The template uses Ubuntu 22.04 LTS from Canonical. No additional setup required.

#### Azure Compute Gallery
To use a custom image from your Azure Compute Gallery:
1. During deployment, select "Azure Compute Gallery" as image source
2. Provide:
   - Gallery name
   - Image definition name
   - Image version (or "latest")
   - Resource group containing the gallery

The template will automatically use your custom image instead of the marketplace image.

### Modify Network Address Space

Update variables in [mainTemplate.json](mainTemplate.json):

```JSON
"vnetAddressPrefix": "10.10.0.0/16",
"appGwSubnetPrefix": "10.10.0.0/24",
"vmSubnetPrefix": "10.10.1.0/24"
```

### Add Custom NSG Rules

Add rules to the `networkSecurityGroups` resource in [mainTemplate.json](mainTemplate.json).

## Security Considerations

* **TLS Certificate**: Stored securely in auto-created Key Vault, never in plain text
* **Certificate Upload**: Handled securely through Azure Portal UI or as securestring parameter
* **Managed Identity**: Auto-created with minimal permissions (Key Vault secret Get only)
* **Key Vault**: Soft delete enabled with 90-day retention, access policies restricted to managed identity
* **Authentication**: Both SSH key (recommended) and password authentication enabled
  * **Default Password**: `<YOUR_SECURE_PASSWORD>` - **CHANGE THIS IMMEDIATELY** in production
  * SSH key authentication is recommended for production use
* **WAF Protection**: OWASP 3.2 ruleset for common web vulnerabilities
* **Network Access**: VM has public IP for troubleshooting
  * Ports 22 (SSH), 80 (HTTP), 443 (HTTPS) open from Internet
  * **Production**: Restrict NSG rules to specific IP ranges
* **NSG Rules**: Current configuration allows access from any source (\*) - **restrict in production**
* **Unique Naming**: Resources use uniqueString() to prevent naming conflicts

## Troubleshooting

### Backend Pool Unhealthy

**Option 1: Direct SSH Access (Fastest)**

```Shell
# Get the VM public IP
VM_PUBLIC_IP=$(az deployment group show \
  --resource-group solution-template-rg \
  --name <deployment-name> \
  --query properties.outputs.vmPublicIp.value -o tsv)

# SSH directly to the VM
ssh azureuser@$VM_PUBLIC_IP
# Password: <YOUR_SECURE_PASSWORD> (if using password auth)

# Check OpenClaw status
sudo systemctl status openclaw
sudo journalctl -u openclaw -n 100

# Test locally
curl http://localhost:80

# Check installation logs
sudo cat /var/log/azure/custom-script/handler.log
```

**Option 2: Remote Command Execution**

```Shell
# Check OpenClaw status via Azure CLI
az vm run-command invoke \
  --resource-group solution-template-rg \
  --name ubuntu-vm \
  --command-id RunShellScript \
  --scripts "systemctl status openclaw && journalctl -u openclaw -n 50 && cat /var/log/azure/custom-script/handler.log"
```

**Option 3: Test Direct VM Access**

```Shell
# Test HTTP directly to VM's public IP
curl http://$VM_PUBLIC_IP:80

# Test from your browser
open http://$VM_PUBLIC_IP
```

### Key Vault Access Issues

If the Application Gateway cannot access the certificate:

```Shell
# Get the Key Vault name from deployment outputs
KV_NAME=$(az deployment group show \
  --resource-group solution-template-rg \
  --name <deployment-name> \
  --query properties.outputs.keyVaultName.value -o tsv)

# Verify the managed identity has access
az keyvault show --name $KV_NAME --query properties.accessPolicies
```

### Certificate Issues (HTTPS Mode Only)

If the certificate is invalid or cannot be loaded when using HTTPS:

```bash
# Verify the certificate was uploaded correctly
az keyvault secret show --vault-name $KV_NAME --name tls-certificate

# Check certificate validity (decode and inspect)
az keyvault secret show --vault-name $KV_NAME --name tls-certificate \
  --query value -o tsv | base64 -d > downloaded-cert.pfx

openssl pkcs12 -in downloaded-cert.pfx -nokeys -passin pass:"" | openssl x509 -noout -dates
```

### Backend Port Connection Issues

If the Application Gateway cannot reach the backend:

```bash
# Verify the backend is listening on port 18789
az vm run-command invoke \
  --resource-group solution-template-rg \
  --name ubuntu-vm \
  --command-id RunShellScript \
  --scripts "netstat -tlnp | grep 18789 || ss -tlnp | grep 18789"

# Check NSG rules allow port 18789
az network nsg rule list \
  --resource-group solution-template-rg \
  --nsg-name ubuntu-vm-nsg \
  --query "[?destinationPortRange=='18789']"
```

### Deployment Fails

Check deployment logs:

```Shell
az deployment group show \
  --resource-group solution-template-rg \
  --name <deployment-name> \
  --query properties.error
```

## Resources

* [Azure Application Gateway Documentation](https://docs.microsoft.com/azure/application-gateway/)
* [Azure Marketplace Documentation](https://docs.microsoft.com/azure/marketplace/)
* [ARM Template Reference](https://docs.microsoft.com/azure/templates/)
* [createUiDefinition.json Reference](https://docs.microsoft.com/azure/azure-resource-manager/managed-applications/create-uidefinition-overview)

## License

This sample is provided as-is under the MIT License. See LICENSE file for details.

## Contributing

Contributions are welcome! Please submit issues and pull requests to improve this solution template.

***


**Version**: 2.0.0\
**Last Updated**: February 13, 2026

## Changelog

### Version 2.0.0 (February 13, 2026)
- ✅ Made HTTPS/TLS optional (defaults to HTTP mode)
- ✅ Added Azure Compute Gallery image support
- ✅ Changed backend port from 80 to 18789
- ✅ Managed Identity always created (not conditional)
- ✅ Fixed non-interactive deployment issues
- ✅ Improved error handling and validation

### Version 1.0.0 (February 2026)
- Initial release with mandatory HTTPS
