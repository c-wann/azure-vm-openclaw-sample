# Solution Template Package Checklist

**Date**: February 16, 2026  
**Package**: solution-template.zip

## ✅ Credential Sanitization Completed

### Files Cleaned
All credential information has been removed from the following files:

1. **parameters-http-marketplace.json**
   - ❌ Real SSH key → ✅ Replaced with `<YOUR_SSH_PUBLIC_KEY>`
   
2. **parameters-http-gallery.json**
   - ❌ Real SSH key → ✅ Replaced with `<YOUR_SSH_PUBLIC_KEY>`
   - ❌ Real Compute Gallery details → ✅ Replaced with placeholders

3. **parameters.json**
   - ❌ Real SSH key → ✅ Replaced with `<YOUR_SSH_PUBLIC_KEY>`
   - ❌ Real base64-encoded certificate → ✅ Replaced with `<BASE64_ENCODED_PFX_CERTIFICATE_HERE>`

### Files Verified Clean
The following files were verified to contain NO hardcoded credentials:

- ✅ **mainTemplate.json** - Only parameter definitions, no default credential values
- ✅ **createUiDefinition.json** - Only UI defaults (names, sizes, etc.)

## 📦 Package Contents

**File**: solution-template.zip  
**Size**: 6.8 KB  
**Contains**:
- mainTemplate.json (23,686 bytes)
- createUiDefinition.json (13,109 bytes)

### What's EXCLUDED from Package
The following files are intentionally **NOT** included in the marketplace package:
- ❌ parameters-http-marketplace.json (testing only)
- ❌ parameters-https-marketplace.json (testing only)
- ❌ parameters-http-gallery.json (testing only)
- ❌ parameters.json (testing only)
- ❌ README.md (not required for marketplace)
- ❌ MARKETPLACE_PUBLISHING_GUIDE.md (internal use)
- ❌ CHANGES.md (internal use)
- ❌ .git/ (version control)
- ❌ .gitignore (version control)

## 🔒 Security Verification

### No Hardcoded Credentials
The package has been verified to NOT contain:
- ✅ No SSH public/private keys
- ✅ No certificates or certificate data
- ✅ No passwords (including sample passwords)
- ✅ No API keys or tokens
- ✅ No Azure subscription IDs
- ✅ No resource group names or gallery names

### Parameter Security
All sensitive parameters are properly defined as:
- `type: "securestring"` for passwords and certificate passwords
- User-provided at deployment time
- Never stored in template with default values

## 📋 Pre-Submission Checklist

Before uploading to Partner Center:

- [x] Credentials removed from all files
- [x] Package contains only mainTemplate.json and createUiDefinition.json
- [x] Package size is reasonable (6.8 KB)
- [ ] Template validated with ARM-TTK
- [ ] UI tested in Azure Portal sandbox
- [ ] Test deployment successful (HTTP mode)
- [ ] Test deployment successful (HTTPS mode)
- [ ] Test deployment successful (Azure Compute Gallery)
- [ ] Documentation reviewed
- [ ] All links in marketplace listing verified

## 🚀 Next Steps

1. **Run ARM-TTK Validation**:
   ```powershell
   Test-AzTemplate -TemplatePath mainTemplate.json
   ```

2. **Test UI in Sandbox**:
   - Go to https://portal.azure.com/#create/Microsoft.CustomDeployment
   - Click "Build your own template in the editor"
   - Load createUiDefinition.json in sandbox

3. **Upload to Partner Center**:
   - Login to https://partner.microsoft.com/dashboard
   - Navigate to your offer
   - Technical Configuration → Upload solution-template.zip

4. **Verify Package After Upload**:
   - Partner Center will validate the package
   - Check for any warnings or errors
   - Ensure preview deployment works

## 📝 Notes

- **Parameter files** (parameters-*.json) are kept in the repository for testing purposes but contain NO real credentials
- Use these files by replacing placeholder values with your actual values during testing
- Never commit real credentials to version control
- When sharing the repository, these sanitized parameter files are safe to include

## ⚠️ Important Reminders

1. **Before ANY test deployment**, replace placeholders in parameter files:
   - `<YOUR_SSH_PUBLIC_KEY>` → Your actual SSH public key
   - `<BASE64_ENCODED_PFX_CERTIFICATE_HERE>` → Your base64-encoded certificate (for HTTPS)
   - `<YOUR_COMPUTE_GALLERY_NAME>` → Your gallery name (for custom images)

2. **Never commit**:
   - Real SSH keys
   - Real certificates
   - Real passwords
   - Real Azure resource names that expose your infrastructure

3. **The marketplace package (solution-template.zip)**:
   - Is ready for submission
   - Contains no credentials
   - Users will provide their own credentials during deployment
