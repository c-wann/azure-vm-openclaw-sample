# Azure Marketplace Publishing Guide
## Solution Template: Application Gateway with Ubuntu VM

This guide walks you through the complete process of publishing this solution template to Azure Marketplace via Microsoft Partner Center.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Package Preparation](#package-preparation)
3. [Partner Center Setup](#partner-center-setup)
4. [Offer Configuration](#offer-configuration)
5. [Plan Configuration](#plan-configuration)
6. [Technical Assets](#technical-assets)
7. [Marketing Content](#marketing-content)
8. [Preview Audience](#preview-audience)
9. [Certification & Validation](#certification--validation)
10. [Publishing](#publishing)

---

## Prerequisites

### 1. Partner Center Account

- **Microsoft Partner Network (MPN) ID**: Required for commercial marketplace
- **Commercial Marketplace Program**: Must be enrolled
- **Publisher Profile**: Verified and approved

**Action Items:**
- [ ] Register at [Partner Center](https://partner.microsoft.com/dashboard)
- [ ] Enroll in Commercial Marketplace program
- [ ] Complete payout and tax profiles
- [ ] Verify publisher identity (can take 3-5 business days)

### 2. Azure Subscription

- **Testing Subscription**: For validating deployments
- **Service Principal**: Optional, for automated testing

### 3. Technical Requirements

- [ ] ARM template validated with ARM-TTK
- [ ] createUiDefinition.json tested in sandbox
- [ ] Successful test deployment completed
- [ ] Documentation reviewed

---

## Package Preparation

### Step 1: Validate ARM Template

```bash
# Install ARM-TTK (PowerShell)
# https://github.com/Azure/arm-ttk

# Run validation
Test-AzTemplate -TemplatePath ./mainTemplate.json

# Validate deployment
az deployment group validate \
  --resource-group test-rg \
  --template-file mainTemplate.json \
  --parameters @parameters.json
```

### Step 2: Test UI Definition

1. Open the [UI Definition Sandbox](https://portal.azure.com/#blade/Microsoft_Azure_CreateUIDef/SandboxBlade)
2. Copy the contents of `createUiDefinition.json`
3. Paste into the sandbox
4. Test all steps and validate parameter collection

### Step 3: Perform Test Deployment

**Important**: Deploy in HTTP mode first for quick validation:

```bash
# Create test resource group
az group create --name marketplace-test-rg --location eastus

# Test with HTTP mode (no certificate needed)
az deployment group create \
  --resource-group marketplace-test-rg \
  --template-file mainTemplate.json \
  --parameters @parameters-http-marketplace.json \
  --name test-deployment

# Verify all resources
az resource list --resource-group marketplace-test-rg -o table

# Get deployment outputs
az deployment group show \
  --resource-group marketplace-test-rg \
  --name test-deployment \
  --query 'properties.outputs'

# Test Application Gateway backend health (port 18789)
az network application-gateway show-backend-health \
  --resource-group marketplace-test-rg \
  --name <your-appgw-name>
```

**Test HTTPS Mode** (after HTTP works):

```bash
# Deploy with HTTPS and certificate
CERT_DATA=$(base64 -i test-certificate.pfx)
az deployment group create \
  --resource-group marketplace-test-rg \
  --template-file mainTemplate.json \
  --parameters @parameters-https-marketplace.json \
  --parameters certificateData="$CERT_DATA" \
  --name test-deployment-https
```

### Step 4: Create Package

```bash
# Create the deployment package
zip solution-template.zip mainTemplate.json createUiDefinition.json

# Verify package contents
unzip -l solution-template.zip
```

**Package Contents Checklist:**
- [ ] `mainTemplate.json` (validated)
- [ ] `createUiDefinition.json` (tested)
- [ ] File size < 1GB
- [ ] No extra files included

---

## Partner Center Setup

### Navigate to Commercial Marketplace

1. Log in to [Partner Center](https://partner.microsoft.com/dashboard)
2. Go to **Marketplace offers** > **Overview**
3. Click **+ New offer** > **Azure Application**

### Choose Offer Type

- **Solution Template**: For this project (infrastructure as code)
- Not Managed Application (no managed resource group needed)

---

## Offer Configuration

### 1. Offer Setup

**Offer ID** (unique, permanent identifier):
```
appgw-ubuntu-openclaw-solution
```
- Lowercase, alphanumeric, hyphens only
- Cannot be changed after creation
- Will appear in URL

**Offer Alias** (internal reference):
```
Application Gateway with Ubuntu VM and OpenClaw
```

**Test Drive**: Not applicable for Solution Templates

### 2. Properties

**Categories** (select up to 2):
- Primary: `Networking`
- Secondary: `Compute` or `Web`

**Industries** (optional):
- Select if targeting specific industries
- Examples: Financial Services, Healthcare, Retail

**Legal Terms**:
- [ ] Use **Standard Contract** for Microsoft commercial marketplace
- OR provide custom Terms and Conditions URL

**Privacy Policy URL**:
```
https://yourcompany.com/privacy
```

**Support Contact Information**:
- Name: `Your Support Team`
- Email: `support@yourcompany.com`
- Phone: `+1-XXX-XXX-XXXX`

**Engineering Contact** (for certification):
- Name: `Your Engineering Team`
- Email: `engineering@yourcompany.com`

### 3. Offer Listing

**Name** (appears in marketplace):
```
Application Gateway with WAF and Ubuntu VM
```
- Max 200 characters
- Should be descriptive and SEO-friendly

**Search Results Summary** (appears in search):
```
Deploy a production-ready web infrastructure with Azure Application Gateway v2, optional WAF protection, and Ubuntu VM running OpenClaw with automated TLS configuration.
```
- Max 100 characters
- Focus on key benefits

**Short Description**:
```
Complete web application infrastructure featuring Application Gateway with TLS termination, optional WAF protection, autoscaling capabilities, and an Ubuntu 22.04 VM pre-configured with OpenClaw and Docker.
```
- Max 256 characters

**Description** (full marketplace listing):
```markdown
## Overview

Deploy a production-ready web application infrastructure on Azure with a single click. This solution template provisions a complete stack including Application Gateway v2 with TLS termination, optional Web Application Firewall (WAF) protection, and an Ubuntu Linux VM running OpenClaw.

## Key Features

### 🔒 Enterprise-Grade Security
- **TLS/SSL Termination**: Automated certificate management via Key Vault
- **WAF Protection**: OWASP 3.2 ruleset (optional)
- **Managed Identity**: Secure, passwordless authentication
- **Network Isolation**: Backend resources protected from direct internet access

### ⚡ High Performance & Scalability
- **Application Gateway v2**: Modern, high-performance load balancer
- **Autoscaling**: Automatic capacity adjustment (1-100 instances)
- **Standard SKU Public IP**: Enhanced reliability and performance
- **Health Probes**: Automatic backend health monitoring

### 🚀 Quick Deployment
- **Fully Automated**: Complete infrastructure in minutes
- **Pre-configured Networking**: VNet, subnets, NSG, and routing
- **OpenClaw Ready**: VM pre-configured with Docker and application code
- **Zero Manual Configuration**: All components auto-configured and integrated

## What Gets Deployed

- **Virtual Network**: 10.10.0.0/16 with dedicated subnets
- **Application Gateway v2**: With HTTPS listener and backend pool
- **Key Vault**: Auto-created for secure certificate storage
- **Managed Identity**: For secure Key Vault access
- **Ubuntu 22.04 LTS VM**: Pre-configured with OpenClaw and Docker
- **Network Security Group**: With security rules
- **Public IP Address**: Standard SKU for the gateway
- **Optional WAF Policy**: OWASP 3.2 ruleset

## Use Cases

- **Web Application Hosting**: Production-ready infrastructure
- **Development & Testing**: Quick environment provisioning
- **Proof of Concept**: Evaluate Azure Application Gateway features
- **Learning & Training**: Hands-on with Azure networking and security

## Prerequisites

You will need:
- A valid TLS certificate in PFX format
- SSH public key for VM authentication
- Basic understanding of Azure networking

## Support

- Full documentation included
- Community support via GitHub
- Commercial support available

## Pricing

You pay only for the Azure resources consumed:
- Application Gateway (hourly + capacity units)
- Virtual Machine (compute hours)
- Network egress (data transfer)
- Key Vault (transactions)

No additional software fees.
```

**Privacy Policy URL**:
```
https://yourcompany.com/privacy-policy
```

**Useful Links** (optional):
- Documentation: `https://github.com/yourrepo/wiki`
- Support: `https://yourcompany.com/support`

### 4. Marketing Assets

#### Logo Requirements

**Small (48x48 px)**: PNG format
- Used in search results
- Simple, clear icon

**Medium (90x90 px)**: PNG format
- Used in offer details
- Same design as small

**Large (216x216 px)**: PNG format
- Used in featured listings
- High quality, recognizable

**Wide (255x115 px)**: PNG format
- Used in banner displays
- Should include product name or tagline

**Hero (815x290 px)**: PNG format (optional)
- Featured placement
- Eye-catching, professional

**Logo Design Tips:**
- Transparent background
- High contrast for visibility
- No text in small logos
- Consistent branding

#### Screenshots (1-5 required)

**Recommended Screenshots:**

1. **Deployment UI - Basics Step**
   - Shows VM configuration interface
   - Caption: "Configure VM settings and SSH authentication"

2. **Deployment UI - Application Gateway**
   - Shows WAF and autoscaling settings
   - Caption: "Configure Application Gateway with optional WAF protection"

3. **Deployment UI - TLS Certificate**
   - Shows certificate upload interface
   - Caption: "Upload TLS certificate for HTTPS termination"

4. **Deployed Resources**
   - Azure Portal screenshot showing all resources
   - Caption: "Complete infrastructure deployed with single click"

5. **Application Gateway Overview**
   - Portal view of Application Gateway configuration
   - Caption: "Production-ready Application Gateway with autoscaling"

**Screenshot Requirements:**
- Format: PNG
- Size: 1280x720 px (recommended)
- File size: < 1024 KB each
- High quality, no blurriness

#### Videos (optional but recommended)

**Deployment Demo Video:**
- 2-3 minutes walkthrough
- Show both HTTP and HTTPS deployment options
- Demonstrate Azure Compute Gallery image selection
- Verify deployed resources and port configuration
- Test backend connectivity on port 18789
- Host on YouTube or Vimeo

**Video Format:**
```
Title: Deploy Application Gateway with Ubuntu VM in Minutes
URL: https://youtube.com/watch?v=...
Thumbnail: 1280x720 px
```

### 5. Search Metadata

**Keywords** (max 3):
```
application gateway, waf, load balancer
```

**Industries** (if applicable):
- Select target industries
- Helps with discoverability

---

## Plan Configuration

### Create Solution Template Plan

1. In Partner Center, go to **Plan overview**
2. Click **+ Create new plan**
3. Enter Plan ID: `standard-plan` (cannot be changed)
4. Enter Plan name: `Standard Deployment`

### Plan Listing

**Plan Name**:
```
Standard Deployment
```

**Plan Summary**:
```
Complete web infrastructure with Application Gateway, optional WAF, and Ubuntu VM
```

**Plan Description**:
```
This plan deploys a production-ready web application infrastructure including:

- Azure Application Gateway v2 with autoscaling
- Optional Web Application Firewall (OWASP 3.2)
- Ubuntu 22.04 LTS VM with OpenClaw pre-installed
- Automated TLS certificate configuration via Key Vault
- Complete networking setup (VNet, subnets, NSG)

Perfect for deploying secure, scalable web applications on Azure.
```

### Pricing Model

**Pricing**: Solution templates are typically **BYOL** (Bring Your Own License) or **Free**

Select: **Free** or **BYOL**

**Pricing Details**:
```
This solution template is free. You pay only for Azure resources:
- Application Gateway: Pay-as-you-go (hourly + capacity units)
  - Standard_v2 SKU (HTTP mode): ~$150-200/month
  - WAF_v2 SKU (with WAF): ~$200-250/month
- Virtual Machine: Standard Azure VM pricing (~$70-100/month)
- Storage: Managed disk costs (~$5-10/month)
- Network: Data transfer costs (varies with usage)
- Key Vault: Minimal cost when HTTPS enabled (~$0-1/month)

Estimated cost: 
- HTTP mode (minimal): ~$225-310/month
- HTTPS mode with WAF: ~$275-360/month

Note: Costs vary by region, usage, and configuration.
```

### Markets

**Geographic Availability**:
- [ ] Select all markets
- OR choose specific countries/regions
- Consider compliance requirements (GDPR, etc.)

---

## Technical Assets

### Upload Package

1. Go to **Technical configuration** tab
2. Upload `solution-template.zip`
3. Wait for validation (automatic)

**Package Version**: `1.0.0`
- Use semantic versioning
- Increment for updates

### Deployment Regions

**Allowed Regions** (where customers can deploy):
- [ ] All public Azure regions (recommended)
- OR select specific regions

### Testing Credentials

If your solution requires testing credentials:

**Test Drive Credentials**:
```
Not applicable for Solution Templates
```

**Validation Instructions**:
```markdown
## Deployment Test Instructions

1. Prerequisites:
   - Prepare a test PFX certificate (can be self-signed)
   - Generate an SSH key pair
   - Have Azure subscription with quota for:
     - Standard_D2s_v5 VM
     - Application Gateway v2

2. Deploy via Azure Portal:
   - Use test certificate from: [provide location]
   - SSH public key: [provide test key]
   - Resource group: Create new
   - Region: East US (or any)

3. Validation Steps:
   - Verify all resources deployed successfully
   - Check Application Gateway backend health (should be healthy)
   - Verify certificate loaded in Key Vault
   - Test HTTPS endpoint (may show certificate warning if self-signed)
   - SSH to VM and verify OpenClaw installation:
     ```bash
     ls -la /opt/openclaw
     sudo docker ps
     ```

4. Expected Results:
   - All resources in "Succeeded" state
   - Application Gateway backend pool: Healthy
   - Key Vault contains TLS certificate
   - VM accessible via SSH
   - OpenClaw repository cloned to /opt/openclaw

5. Clean up:
   - Delete resource group after testing
   - Estimated deployment time: 10-15 minutes
```

---

## Marketing Content

### Co-sell with Microsoft (Optional)

If you have a partnership agreement:

1. Navigate to **Co-sell with Microsoft** tab
2. Upload solution documentation
3. Provide reference customers
4. Complete co-sell configuration

**Required Documents**:
- Solution architecture diagram
- Customer success stories
- Reference architectures

### Resell through CSPs (Optional)

**Cloud Solution Provider Program**:
- [ ] Make available to all CSP partners
- [ ] Make available to specific CSP partners only
- [ ] Not available through CSP channel

---

## Preview Audience

### Add Preview Subscriptions

Before going live, test with preview audience:

**Preview Subscription IDs**:
```
xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy
```

**Who Should Be in Preview**:
- Your own test subscription
- Partner testing teams
- Select customers for beta testing
- Sales engineering teams

**Preview Period**:
- Recommend 1-2 weeks for thorough testing
- Test all deployment scenarios
- Verify documentation accuracy

---

## Certification & Validation

### Automatic Validation

Partner Center will automatically check:
- [ ] ARM template syntax
- [ ] createUiDefinition.json syntax
- [ ] Package structure
- [ ] Required metadata present

### Manual Review (by Microsoft)

Microsoft reviewers will verify:
- [ ] Template deploys successfully
- [ ] Resources are created correctly
- [ ] No security vulnerabilities
- [ ] Documentation is accurate
- [ ] UI is user-friendly
- [ ] Proper error handling

**Typical Review Time**: 3-5 business days

### Common Rejection Reasons

❌ **Avoid These Issues**:
1. Hardcoded credentials or secrets
2. Missing parameter descriptions
3. Broken deployment due to resource conflicts
4. Poor error messages
5. Incomplete documentation
6. Non-unique resource naming
7. Missing required metadata
8. Security vulnerabilities
9. Template doesn't deploy in all selected regions
10. UI doesn't match template parameters
11. **Port conflicts**: Ensure backend port (18789) is properly documented
12. **Conditional resources**: Test both HTTP and HTTPS modes
13. **Custom script failures**: Handle non-interactive environments

### Pre-Submission Checklist

- [ ] Template validated with ARM-TTK (all tests pass)
- [ ] UI tested in sandbox (all steps work)
- [ ] **HTTP mode** deployment tested (no certificate)
- [ ] **HTTPS mode** deployment tested (with certificate)
- [ ] **Azure Compute Gallery** deployment tested
- [ ] **Marketplace image** deployment tested
- [ ] Backend port 18789 accessible and documented
- [ ] All parameters documented
- [ ] Error handling implemented
- [ ] Resources use unique naming
- [ ] Secrets use secure parameters
- [ ] Documentation complete and accurate
- [ ] Screenshots clear and professional
- [ ] Legal and support contacts correct
- [ ] Pricing information accurate (HTTP vs HTTPS costs)
- [ ] All required logos uploaded (correct sizes)
- [ ] Custom script works in non-interactive mode
- [ ] Description is clear and compelling

---

## Publishing

### Submit for Review

1. Review all tabs for completeness
2. Click **Review and publish**
3. Check validation status
4. Click **Publish**

### Publication Timeline

1. **Submission**: Immediate
2. **Publisher Sign-off**: 1-3 days (automated validation)
3. **Certification**: 3-5 business days (manual review)
4. **Publishing**: 1-2 hours (goes live)

**Total Time**: ~5-10 business days

### Preview Testing

Once in preview:
1. Test deployment from Azure Portal
2. Verify all features work
3. Check documentation links
4. Review marketplace listing appearance
5. Sign off when ready

### Go Live

After preview approval:
1. Click **Go Live** in Partner Center
2. Microsoft performs final checks (1-2 hours)
3. Offer becomes publicly available
4. Appears in Azure Portal marketplace

---

## Post-Publishing

### Monitor Performance

**Key Metrics to Track**:
- Deployment success rate
- Customer feedback
- Support tickets
- Market penetration

**Partner Center Analytics**:
- Go to **Analyze** > **Summary**
- Track deployments, revenue, ratings

### Handle Customer Feedback

**Ratings & Reviews**:
- Monitor customer reviews
- Respond professionally to feedback
- Use insights for improvements

### Update the Offer

**Making Updates**:
1. Go to offer in Partner Center
2. Update content, template, or pricing
3. Increment version number (e.g., 1.0.0 → 1.1.0)
4. Submit for re-certification
5. Updates typically faster than initial submission

**Update Scenarios**:
- Bug fixes: Patch version (1.0.1)
- New features: Minor version (1.1.0)
- Breaking changes: Major version (2.0.0)

---

## Resources & Support

### Official Documentation

- [Azure Marketplace Documentation](https://docs.microsoft.com/azure/marketplace/)
- [Solution Template Publishing Guide](https://docs.microsoft.com/azure/marketplace/plan-azure-app-solution-template)
- [Partner Center Guide](https://docs.microsoft.com/partner-center/marketplace/)
- [ARM Template Best Practices](https://docs.microsoft.com/azure/azure-resource-manager/templates/best-practices)

### Testing Tools

- [ARM Template Toolkit (ARM-TTK)](https://github.com/Azure/arm-ttk)
- [UI Definition Sandbox](https://portal.azure.com/#blade/Microsoft_Azure_CreateUIDef/SandboxBlade)
- [Azure CLI](https://docs.microsoft.com/cli/azure/)

### Support Channels

- **Partner Center Support**: Help > Support
- **Community Forums**: Microsoft Tech Community
- **Email Support**: mpn@microsoft.com (for partner questions)

---

## Appendix

### A. Sample Test Certificate Generation

For testing purposes only:

```bash
# Generate self-signed certificate
openssl req -x509 -newkey rsa:4096 \
  -keyout test-key.pem \
  -out test-cert.pem \
  -days 365 -nodes \
  -subj "/CN=test.example.com/O=Test Org/C=US"

# Create PFX
openssl pkcs12 -export \
  -out test-certificate.pfx \
  -inkey test-key.pem \
  -in test-cert.pem \
  -passout pass:

# Verify
openssl pkcs12 -in test-certificate.pfx -noout -passin pass:
```

### B. Sample SSH Key Generation

```bash
# Generate SSH key pair
ssh-keygen -t rsa -b 4096 -C "test@example.com" -f ~/.ssh/azure_test_key -N ""

# Get public key
cat ~/.ssh/azure_test_key.pub
```

### C. Resource Naming Convention

This template uses:
```
uniqueString(resourceGroup().id, deployment().name)
```

Generates 13-character unique suffix, ensuring:
- No naming conflicts
- Repeatable deployments
- Global uniqueness for Key Vault, storage, etc.

### D. Estimated Costs

**Monthly Azure Costs** (approximate, varies by region and usage):

| Resource | Configuration | Est. Cost/Month |
|----------|---------------|-----------------|
| Application Gateway | 2 instances, minimal traffic | $150-200 |
| Virtual Machine | Standard_D2s_v5 | $70-100 |
| Managed Disk | 30 GB Premium SSD | $5-10 |
| Public IP | Standard SKU | $3-5 |
| Key Vault | Minimal transactions | $0-1 |
| Network Egress | 100 GB | $5-10 |
| **TOTAL** | | **~$233-326** |

**Note**: Costs vary significantly based on:
- Region selection
- Traffic volume (capacity units)
- VM size selected
- WAF enabled/disabled
- Data transfer

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 2.0.0 | February 13, 2026 | Updated for optional HTTPS, Compute Gallery, port 18789 |
| 1.0.0 | February 2026 | Initial marketplace submission guide |

**Document Owner**: Your Organization  
**Last Updated**: February 13, 2026  
**Contact**: support@yourcompany.com

---

## Quick Reference Checklist

### Before Submission
- [ ] Partner Center account ready
- [ ] Templates validated (ARM-TTK)
- [ ] UI tested (sandbox)
- [ ] Test deployment successful
- [ ] Package created (ZIP)
- [ ] Documentation complete
- [ ] Screenshots ready (5 images)
- [ ] Logos created (all sizes)
- [ ] Legal/support contacts ready

### During Submission
- [ ] Offer details completed
- [ ] Plan configured
- [ ] Technical assets uploaded
- [ ] Marketing content added
- [ ] Preview audience defined
- [ ] All validation passed
- [ ] Published to preview

### After Preview
- [ ] Preview deployment tested
- [ ] Feedback incorporated
- [ ] Go-live approved
- [ ] Monitoring setup
- [ ] Support processes ready

---

**Ready to publish?** Follow this guide step-by-step and you'll have your solution template live on Azure Marketplace! 🚀
