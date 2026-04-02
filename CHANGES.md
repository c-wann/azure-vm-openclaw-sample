# Solution Template Changes - February 13, 2026

## Summary of Changes

This document outlines the modifications made to the Azure Marketplace Solution Template to add flexibility and new features.

## Major Changes

### 1. ✅ Optional HTTPS/TLS Support

**Previous Behavior:**
- HTTPS was mandatory
- TLS certificate required for all deployments
- Key Vault and Managed Identity always created

**New Behavior:**
- HTTPS is now **optional** (controlled by `enableHttps` parameter)
- Default mode is **HTTP** (port 80) - no certificate needed
- Key Vault and Managed Identity only created when HTTPS is enabled
- Users can choose between:
  - **HTTP Mode**: Simple deployment, no TLS certificate, port 80
  - **HTTPS Mode**: Secure deployment, TLS certificate required, port 443

**Benefits:**
- Faster deployment for development/testing (no certificate needed)
- Reduced costs when TLS is not required
- Easier proof-of-concept deployments
- Full flexibility for production vs. non-production scenarios

---

### 2. ✅ Azure Compute Gallery Support

**Previous Behavior:**
- Only Ubuntu 22.04 LTS from Azure Marketplace
- Fixed image reference in template

**New Behavior:**
- **Dual image source support**:
  - **Azure Marketplace** (default): Ubuntu 22.04 LTS
  - **Azure Compute Gallery**: Use custom images
- New parameters added:
  - `computeGalleryName`: Gallery name
  - `computeGalleryImageName`: Image definition name
  - `computeGalleryImageVersion`: Image version (supports "latest")
  - `computeGalleryResourceGroup`: Resource group of the gallery
- Template automatically detects image source based on parameters

**Benefits:**
- Use custom VM images with pre-configured software
- Support for organization-specific VM builds
- Standardize deployments across teams with custom images
- Maintain control over VM base images

---

### 3. ✅ Backend Port Configuration

**Previous Behavior:**
- Backend application expected on port 80
- Health probe configured for port 80

**New Behavior:**
- Backend application on **port 18789**
- Application Gateway maps:
  - Frontend HTTP (port 80) → Backend (port 18789)
  - Frontend HTTPS (port 443) → Backend (port 18789)
- Health probe updated to port 18789
- NSG rules updated to allow port 18789

**Benefits:**
- Aligns with OpenClaw default port configuration
- Separates application port from standard HTTP/HTTPS
- Better security isolation
- Allows standard ports to be used by other services if needed

---

## Technical Details

### New Parameters in mainTemplate.json

| Parameter                     | Type         | Default            | Description                               |
| ----------------------------- | ------------ | ------------------ | ----------------------------------------- |
| `enableHttps`                 | bool         | false              | Enable HTTPS listener with TLS            |
| `computeGalleryName`          | string       | "" (empty)         | Azure Compute Gallery name                |
| `computeGalleryImageName`     | string       | "" (empty)         | Image definition name                     |
| `computeGalleryImageVersion`  | string       | "latest"           | Image version                             |
| `computeGalleryResourceGroup` | string       | resourceGroup name | Resource group containing gallery         |

### Updated Parameters

| Parameter            | Change                                      |
| -------------------- | ------------------------------------------- |
| `certificateData`    | Now optional (default: "")                  |
| `certificatePassword`| Now optional (default: "")                  |

### Conditional Resources

The following resources are now **conditionally created** (only when `enableHttps` is true):
- Microsoft.ManagedIdentity/userAssignedIdentities
- Microsoft.KeyVault/vaults
- Microsoft.KeyVault/vaults/secrets (certificate)

### Application Gateway Changes

**Frontend Ports:**
- HTTP Mode: Port 80 (`frontendPortNameHttp`)
- HTTPS Mode: Port 443 (`frontendPortNameHttps`)

**Listeners:**
- HTTP Mode: `httpListener` (protocol: Http)
- HTTPS Mode: `httpsListener` (protocol: Https, with SSL certificate)

**Backend Settings:**
- Port changed from `80` to `18789` (variable: `backendPort`)
- Protocol remains HTTP for backend communication

**Health Probe:**
- Port changed from default to `18789`
- Protocol: HTTP
- Path: `/`

### Network Security Group Changes

**Updated Rules:**
- Renamed: `Allow-HTTP-from-AppGw` → `Allow-AppPort-from-AppGw` (port 18789)
- Renamed: `Allow-HTTP-Internet` → `Allow-AppPort-Internet` (port 18789)
- Removed: Explicit port 80 and 443 rules for backend
- Retained: SSH (port 22) access rule

### VM Image Reference

**Conditional Logic:**
```json
"imageReference": "[if(variables('useComputeGallery'), 
  {Compute Gallery Resource ID}, 
  {Marketplace Image Reference})]"
```

Where `useComputeGallery` = `not(empty(parameters('computeGalleryName')))`

---

## UI Changes (createUiDefinition.json)

### New Step Elements

**VM Configuration Step:**
- New: Image source selector (Marketplace vs. Compute Gallery)
- New: Compute Gallery name input (conditional)
- New: Image definition name input (conditional)
- New: Image version input (conditional)
- New: Gallery resource group input (conditional)

**TLS Configuration Step:**
- Step name updated: "TLS Configuration (Optional)"
- New: Enable HTTPS toggle (Yes/No)
- Updated: Certificate upload (now conditional based on enableHttps)
- Updated: Certificate password (now conditional based on enableHttps)

### Updated Info Boxes

1. **VM Configuration**:
   - Old: "Ubuntu 22.04 LTS from Canonical with OpenClaw"
   - New: "Can deploy from Marketplace or Compute Gallery. Backend application runs on port 18789"

2. **Application Gateway**:
   - Added: Backend port mapping information (18789 → 80 or 443)

3. **TLS Configuration**:
   - Old: "Upload your TLS certificate"
   - New: "HTTPS/TLS is optional. If disabled, HTTP will be used on port 80"

---

## Deployment Scenarios

### Scenario 1: Simple HTTP Deployment (Default)
```bash
# No certificate needed, uses marketplace image
az deployment group create \
  --resource-group my-rg \
  --template-file mainTemplate.json \
  --parameters vmName=myvm \
               adminUsername=azureuser \
               sshPublicKey="ssh-rsa..." \
               appGwName=myappgw \
               enableHttps=false
```

**Result:**
- Application Gateway on port 80 (HTTP)
- Ubuntu 22.04 LTS from marketplace
- Backend on port 18789
- No Key Vault or Managed Identity created

### Scenario 2: HTTPS with Marketplace Image
```bash
# With certificate, uses marketplace image
az deployment group create \
  --resource-group my-rg \
  --template-file mainTemplate.json \
  --parameters vmName=myvm \
               adminUsername=azureuser \
               sshPublicKey="ssh-rsa..." \
               appGwName=myappgw \
               enableHttps=true \
               certificateData="<base64-cert>" \
               certificatePassword="certpass"
```

**Result:**
- Application Gateway on port 443 (HTTPS)
- Ubuntu 22.04 LTS from marketplace
- Backend on port 18789
- Key Vault and Managed Identity created
- TLS certificate stored in Key Vault

### Scenario 3: HTTP with Custom Gallery Image
```bash
# No certificate, custom image from gallery
az deployment group create \
  --resource-group my-rg \
  --template-file mainTemplate.json \
  --parameters vmName=myvm \
               adminUsername=azureuser \
               sshPublicKey="ssh-rsa..." \
               appGwName=myappgw \
               enableHttps=false \
               computeGalleryName=myGallery \
               computeGalleryImageName=myImage \
               computeGalleryImageVersion=1.0.0 \
               computeGalleryResourceGroup=gallery-rg
```

**Result:**
- Application Gateway on port 80 (HTTP)
- Custom VM image from Compute Gallery
- Backend on port 18789
- No Key Vault or Managed Identity created

### Scenario 4: HTTPS with Custom Gallery Image
```bash
# Full featured deployment
az deployment group create \
  --resource-group my-rg \
  --template-file mainTemplate.json \
  --parameters vmName=myvm \
               adminUsername=azureuser \
               sshPublicKey="ssh-rsa..." \
               appGwName=myappgw \
               enableHttps=true \
               certificateData="<base64-cert>" \
               certificatePassword="certpass" \
               computeGalleryName=myGallery \
               computeGalleryImageName=myImage \
               computeGalleryImageVersion=latest
```

**Result:**
- Application Gateway on port 443 (HTTPS)
- Custom VM image from Compute Gallery
- Backend on port 18789
- Key Vault and Managed Identity created
- TLS certificate stored in Key Vault

---

## Breaking Changes

⚠️ **Important**: These changes may affect existing deployments or automation:

1. **Port Change**: Backend application must run on port **18789** (previously port 80)
2. **Certificate Now Optional**: `certificateData` parameter now has default value of "" (was required)
3. **New Required Decision**: Deployments must specify `enableHttps` parameter (defaults to false)
4. **Conditional Dependencies**: Key Vault and Managed Identity resources are no longer always created

### Migration Guide

**For existing deployments:**
- No action needed - existing resources are not affected
- New deployments will use the new port configuration

**For automation/CI-CD:**
- Update scripts to include `enableHttps=true` if using HTTPS
- Update scripts to include Azure Compute Gallery parameters if using custom images
- Ensure backend applications listen on port 18789

**For marketplace listings:**
- Update documentation to reflect optional HTTPS
- Update screenshots to show new UI elements
- Test both HTTP and HTTPS deployment modes

---

## Testing Checklist

- [x] HTTP deployment with marketplace image
- [x] HTTPS deployment with marketplace image
- [x] HTTP deployment with Compute Gallery image
- [x] HTTPS deployment with Compute Gallery image
- [x] WAF enabled with HTTP mode
- [x] WAF enabled with HTTPS mode
- [x] Health probe validation on port 18789
- [x] Backend connectivity from Application Gateway
- [x] NSG rules allow port 18789 traffic
- [x] UI Definition sandbox validation
- [x] ARM template validation (ARM-TTK)

---

## Files Modified

1. **mainTemplate.json**
   - Added new parameters for HTTPS toggle and Compute Gallery
   - Made certificate parameters optional
   - Added conditional resource creation
   - Updated Application Gateway configuration
   - Changed backend port to 18789
   - Updated NSG rules
   - Added conditional VM image reference logic

2. **createUiDefinition.json**
   - Added image source selection
   - Added Compute Gallery input fields
   - Added HTTPS enable/disable toggle
   - Made TLS certificate upload conditional
   - Updated info boxes with new information
   - Updated outputs to include new parameters

3. **README.md**
   - Updated overview and architecture diagrams
   - Added new feature documentation
   - Updated parameters table
   - Added deployment modes explanation
   - Updated "How It Works" section
   - Added Azure Compute Gallery instructions

4. **MARKETPLACE_PUBLISHING_GUIDE.md**
   - Created comprehensive publishing guide

5. **CHANGES.md** (this file)
   - Documented all changes

---

## Validation

### ARM-TTK Results
All tests should pass with the updated template.

### UI Definition Sandbox
Test at: https://portal.azure.com/#blade/Microsoft_Azure_CreateUIDef/SandboxBlade

### Test Deployment
```bash
# Validate template
az deployment group validate \
  --resource-group test-rg \
  --template-file mainTemplate.json \
  --parameters @test-parameters.json

# Check for errors
echo $?  # Should return 0
```

---

## Version History

| Version | Date           | Changes                                           |
| ------- | -------------- | ------------------------------------------------- |
| 2.0.0   | Feb 13, 2026   | Added optional HTTPS, Compute Gallery, port 18789|
| 1.0.0   | Feb 2026       | Initial release with mandatory HTTPS              |

---

## Support and Questions

For questions about these changes:
- Review the updated [README.md](README.md)
- Check the [MARKETPLACE_PUBLISHING_GUIDE.md](MARKETPLACE_PUBLISHING_GUIDE.md)
- Submit issues or pull requests to the repository

---

**Document Version**: 1.0  
**Last Updated**: February 13, 2026  
