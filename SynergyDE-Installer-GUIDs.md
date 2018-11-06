# Overview
In order for Powershell DSC's MsiPackage Task to work you MUST provide the `PackageGuid` ([Powershell DSC: MsiPackage](https://github.com/PowerShell/PSDscResources#msipackage)). There are a couple of ways to get this GUID but the easiest is to use Orca ([Microsoft Docs: Orca.exe](https://docs.microsoft.com/en-us/windows/desktop/msi/orca-exe)), Look at the `Property` Table then Look at the `ProductCode`

In theory, Synergex should document this themselves, but currently do not (See [Synergex Ideas:  Consider Documenting ProductCode (PackageGuid) Information For Each Runtime Installer](https://synergexresourcecenter.force.com/siteidea?id=0870d000000XjjiAAC)). However, until they do, we can use this wiki.

# Versions
## 10.3.1B
### 101SDE1031B
`{19060738-D564-467E-8389-23EEC004FE15}`
### 104SDE1031B
`{AFB229F7-BC84-43D3-BC8F-A76A1440EC3C}`

## 10.3.3E
### 101SDE1033E
`{CFAE637E-A59F-49FC-A1C1-BBCB7C356E6A}`
### 104SDE1033E
`{F8241E20-562A-45E0-AA45-040FAD6AAD9E}`

## 10.3.3F
### 101SDE1033F
`{BA4D0151-279D-4D5A-914F-F8E875643990}`
### 104SDE1033F
`{28B1A806-D679-4DF8-93BD-08EEDAE6F4F1}`