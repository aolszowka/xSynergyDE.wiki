# Overview
In order for Powershell DSC's MsiPackage Task to work you MUST provide the `PackageGuid` ([Powershell DSC: MsiPackage](https://github.com/PowerShell/PSDscResources#msipackage)). There are a couple of ways to get this GUID but the easiest is to use Orca ([Microsoft Docs: Orca.exe](https://docs.microsoft.com/en-us/windows/desktop/msi/orca-exe)), Look at the `Property` Table then Look at the `ProductCode`

In theory Synergex should document this themselves; however until they do we can use this wiki.

# Versions
## 10.3.3F
### 101SDE1033F
`{BA4D0151-279D-4D5A-914F-F8E875643990}`
### 104SDE1033F
`{28B1A806-D679-4DF8-93BD-08EEDAE6F4F1}`