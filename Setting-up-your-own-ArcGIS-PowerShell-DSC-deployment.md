# **Setting up your own ArcGIS PowerShell DSC deployment**

# Automating ArcGIS Enterprise Installations and Upgrades with PowerShell DSC

## Overview
PowerShell DSC (Desired State Configuration) is a powerful tool for automating the deployment and management of ArcGIS Enterprise. This repository provides a set of PowerShell scripts that help standardize, simplify, and scale ArcGIS Enterprise deployments and upgrades.

## Why Use PowerShell DSC?
PowerShell DSC offers numerous advantages, including:
- **Standardization**: Ensures consistent deployments across environments.
- **Automation**: Reduces manual effort and human error.
- **Scalability**: Supports large-scale deployments with ease.
- **Version Control**: Keeps track of configuration changes.
- **Customization**: Adaptable to various IT environments and requirements.

## Repository Contents
This repository contains:
- **PowerShell DSC Helper Scripts**: Scripts to assist with setting up and managing DSC configurations, as well as installing, upgrading and troubleshooting ArcGIS deployments using PowerShell DSC.

## Initial Deployment Steps

### 1. Prerequisites
Ensure you have the following before deploying:
- Licenses for all Esri software you'd like to install
- Certificates for your deployment (this includes `.cer` or `.crt` format public key certificates for building trust chains, as well as `.pfx` private key certificates for encryption)
- Domain Service Account: `domain\SvcAccount`
- MyEsri account (SAML logins are not supported for DSC downloads)
- Required Ports Open:
  - see full list of required ports for ArcGIS Enterprise [here](https://enterprise.arcgis.com/en/system-requirements/latest/windows/pdf/ports-enterprise-deploy-dgm.pdf) , as well as the Windows Remote Management ports used by PowerShell DSC `:5985/:5986`, and the SMB protocol port used by the transfer Helper Scripts `:445`
- Necessary ArcGIS Enterprise file path exclusions added to your antivirus software:
  - See [this document](https://trust.arcgis.com/en/customer-documents/ArcGIS_Enterprise_AV_Guidance.pdf?p=0.4890488106798805) in the ArcGIS Trust Center for full list of exclusion paths needed.  Note: ArcGIS login required.
- A supported web browser (Edge, Firefox or Chrome)
- All machine names and aliases to be used in the deployment
- Any ODBC drivers that will be installed

For Disconnected Environments _In addition to the prerequisites listed above_
- Installer files downloaded from My Esri
- Esri patches downloaded from the Esri Support site
- (If installing Enterprise 11.1+) The Microsoft IIS dependencies for Web Adaptor `Web Deploy 4.0` and the `ASP .NET 8.x Hosting Bundle`

### 2. Set Up PowerShell DSC Environment
- Run the [`enterPsSession.ps1`](https://github.com/BrendanEsri/PowerShell-DSC-Scripts/blob/main/1_settingUpPowerShellDsc/enterPSSession.ps1) Helper Script to test for Windows Remote Management connectivity between nodes.
- Run the [`clearDscCache.ps1`](https://github.com/BrendanEsri/PowerShell-DSC-Scripts/blob/main/1_settingUpPowerShellDsc/clearDscCache.ps1) and [`localLcmSet.ps1`](https://github.com/BrendanEsri/PowerShell-DSC-Scripts/blob/main/1_settingUpPowerShellDsc/localLcmSet.ps1) Helper Scripts to clean up and configure the PowerShell DSC environment
- Install the ArcGIS PowerShell DSC module:
  - **[Installation Guide](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#install-powershell-dsc-module-for-arcgis)**
  - Alternatively, you can use the [`downloadUpgradeArcgisModule.ps1`](https://github.com/BrendanEsri/PowerShell-DSC-Scripts/blob/main/2_settingUpArcgisModule/downloadUpgradeArcgisModule.ps1) Helper Script, which will remove any existing module from each machine and download the most-recent version of the ArcGIS module.  _This script requires internet access._
- If in a disconnected environment, ensure all required files are downloaded manually to each machine in the deployment.  After downloading the module manually to the orchestration server, you may optionally use the [`transferModule.ps1`](https://github.com/BrendanEsri/PowerShell-DSC-Scripts/blob/main/2_settingUpArcgisModule/transferModule.ps1) script to move the module to each node in the deployment. _This script does not require internet access._

### 3. Set Up Server Environment
- Define the folder structure for certificates, licenses, passwords, installers and patches (only needed if in a disconnected environment), DSC configuration files and helper scripts.
- Transfer the certificates, licenses, any ODBC drivers, and installers and patches (if disconnected) to all nodes in the deployment using the [`transferCertificates.ps1`](https://github.com/BrendanEsri/PowerShell-DSC-Scripts/blob/main/3_settingUpServerEnvironment/transferCertificates.ps1), [`transferLicenses.ps1`](https://github.com/BrendanEsri/PowerShell-DSC-Scripts/blob/main/3_settingUpServerEnvironment/transferLicenses.ps1), [`transferODBC.ps1`](https://github.com/BrendanEsri/PowerShell-DSC-Scripts/blob/main/3_settingUpServerEnvironment/transferODBC.ps1), and [`transferInstallers.ps1`](https://github.com/BrendanEsri/PowerShell-DSC-Scripts/blob/main/3_settingUpServerEnvironment/forDisconnectedEnvironments/transferInstallers.ps1) Helper Scripts
- Generate password files using the [`generatePwFiles.ps1`](https://github.com/BrendanEsri/PowerShell-DSC-Scripts/blob/main/3_settingUpServerEnvironment/generatePwFiles.ps1) Helper Script

### 4. Build the JSON Configuration File
- Use a text editor like Visual Studio Code or Notepad++.
- Reference the sample configuration templates as a starting point:
  - **[Sample Configurations](https://github.com/Esri/arcgis-powershell-dsc/tree/main/SampleConfigs)**
- Follow variable reference guides to fine-tune your .json configuration file to your deployment:
  - **[Variable Reference Guide](https://github.com/Esri/arcgis-powershell-dsc/wiki#:~:text=Variable%20Reference%20Guides)**

### 5. Deploy ArcGIS Enterprise
Open PowerShell ISE and change the working directory to the root of your folder structure
```powershell
cd C:\Automation
```
Use the `Invoke-ArcGISConfiguration` cmdlet to execute the deployment:
```powershell
Invoke-ArcGISConfiguration -ConfigurationParametersFile "C:\Automation\dsc\BaseEnterpriseDeployment.json" -Mode InstallLicenseConfigure -DebugSwitch
```
Alternatively, use the [`InvokeScript_Install.ps1`](https://github.com/BrendanEsri/PowerShell-DSC-Scripts/blob/main/4_deployment/InvokeScript_Install.ps1) Helper Script which performs both of the above commands for you.
More details on the Invoke cmdlet:
- **[Command Line Parameters](https://github.com/Esri/arcgis-powershell-dsc/wiki/PowerShell-DSC-ArcGIS-Module-Command-Line-Parameters)**

## Upgrade Process
Upgrades follow a similar process to initial deployments:
1. **Check Prerequisites**
2. **Update PowerShell DSC Environment**
3. **Update Server Environment**
4. **Modify JSON Configuration File**
5. **Run the Upgrade Command**
   ```powershell
   Invoke-ArcGISConfiguration -ConfigurationParametersFile "C:\Automation\dsc\BaseEnterpriseDeployment.json" -Mode Upgrade
   ```

## Troubleshooting
- **Check Logs**: Review logs for errors and warnings including PowerShell logs, ArcGIS Enterprise application logs and Windows Event Viewer logs.
- **Validate Configuration**: Ensure the JSON configuration file is properly structured using a .json validator.
- **Check for network issues**: Use commands like `netstat -ano` in Command Prompt or `test-netconnection -computername server.domain.com -port 7443` in PowerShell to test for network-related problems between nodes
- **Reference Documentation**: **[Issues forum](https://github.com/Esri/arcgis-powershell-dsc/issues)**, **[Discussions forum](https://github.com/Esri/arcgis-powershell-dsc/discussions)**

## Resources
- **[ArcGIS PowerShell DSC Module](https://github.com/Esri/arcgis-powershell-dsc)**
- **[PowerShell DSC Helper Scripts](https://github.com/BrendanEsri/PowerShell-DSC-Scripts)**
- **[Esri Developer Community](https://community.esri.com/t5/developers/ct-p/developers)**

---
This GitHub wiki serves as a guide for using PowerShell DSC to automate ArcGIS Enterprise installations and upgrades efficiently. For further inquiries, feel free to submit an issue on this repository.