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
- **PowerShell DSC Helper Scripts**: Scripts to assist with setting up and managing DSC configurations.
- **Configuration Templates**: JSON files that define ArcGIS Enterprise deployments.
- **Deployment Automation**: Scripts for installing, upgrading, and troubleshooting ArcGIS Enterprise.

## Initial Deployment Steps

### 1. Prerequisites
Ensure you have the following before deploying:
- Domain Service Account: `domain\SvcAccount`
- MyEsri account (SAML logins are not supported for DSC downloads)
- Required Ports Open:
  - `:6443`, `:7443`, `:2443`, `:5985/:5986`, `:445`
- Necessary file paths:
  - `/Program Files/ArcGIS/Portal`
  - `/arcgisportal/db`
  - `/arcgisserver/config-store`
  - `/Program Files/ArcGIS/Server`

### 2. Set Up PowerShell DSC Environment
- Install the ArcGIS PowerShell DSC module:
  - [[Installation Guide](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#install-powershell-dsc-module-for-arcgis)](https://github.com/Esri/arcgis-powershell-dsc/wiki/Getting-Started#install-powershell-dsc-module-for-arcgis)
- If in a disconnected environment, ensure all required files are downloaded manually.

### 3. Set Up Server Environment
- Define the folder structure for installation packages, patches, and configurations.
- Ensure proper network configurations and permissions.

### 4. Build the JSON Configuration File
- Use a text editor like Visual Studio Code or Notepad++.
- Reference the sample configuration templates:
  - [[Sample Configurations](https://github.com/Esri/arcgis-powershell-dsc/tree/main/SampleConfigs)](https://github.com/Esri/arcgis-powershell-dsc/tree/main/SampleConfigs)
- Follow variable reference guides:
  - [[Variable Reference Guide](https://github.com/Esri/arcgis-powershell-dsc/wiki#:~:text=Variable%20Reference%20Guides)](https://github.com/Esri/arcgis-powershell-dsc/wiki#:~:text=Variable%20Reference%20Guides)

### 5. Deploy ArcGIS Enterprise
Use the `Invoke-ArcGISConfiguration` cmdlet to execute the deployment:
```powershell
Invoke-ArcGISConfiguration -ConfigurationParametersFile "C:\Automation\dsc\BaseEnterpriseDeployment.json" -Mode Install -Credential domain\username
```
More details:
- [[Command Line Parameters](https://github.com/Esri/arcgis-powershell-dsc/wiki/PowerShell-DSC-ArcGIS-Module-Command-Line-Parameters)](https://github.com/Esri/arcgis-powershell-dsc/wiki/PowerShell-DSC-ArcGIS-Module-Command-Line-Parameters)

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
- **Check Logs**: Review logs for errors and warnings.
- **Validate Configuration**: Ensure the JSON configuration file is properly structured.
- **Manually Run PowerShell DSC Scripts**: Run scripts individually to identify failures.
- **Reference Documentation**: [[Troubleshooting Guide](https://github.com/Esri/arcgis-powershell-dsc)](https://github.com/Esri/arcgis-powershell-dsc)

## Resources
- **ArcGIS PowerShell DSC Module**: [[GitHub Repository](https://github.com/Esri/arcgis-powershell-dsc)](https://github.com/Esri/arcgis-powershell-dsc)
- **PowerShell DSC Helper Scripts**: [[GitHub Repository](https://github.com/BrendanEsri/PowerShell-DSC-Scripts)](https://github.com/BrendanEsri/PowerShell-DSC-Scripts)
- **Esri Developer Community**: [[Esri Dev Community](https://community.esri.com/t5/developers/ct-p/developers)](https://community.esri.com/t5/developers/ct-p/developers)

---
This GitHub wiki serves as a guide for using PowerShell DSC to automate ArcGIS Enterprise installations and upgrades efficiently. For further inquiries, feel free to submit an issue on this repository.