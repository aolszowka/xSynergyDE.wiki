# Overview
Chances are if you are going to automate the install of SynergyDE via Powershell DSC's MsiPackage ([Powershell DSC: MsiPackage](https://github.com/PowerShell/PSDscResources#msipackage)) you are going to want to customize what you install.

Synergex does not currently document the runtime features exposed by their installers (See [Synergex Ideas:  Considering Documenting Available Features For Each Runtime Installer](https://synergexresourcecenter.force.com/apex/SiteIdea?id=0870d000000XjjnAAC)). Until then we can use this wiki page:

# Synergy 10.3.1B-10.3.3F
| Feature | Title                                       | Description                                                                                                                                                |
|---------|---------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| CC      | Core Components                             | Includes License Manager, Synergy Runtime, and other components necessary to run typical Synergy applications.  (It must be installed on your system.)     |
| CN      | Connectivity Series                         | Includes xfODBC and SQL Connection.                                                                                                                        |
| EG      | Examples                                    | Includes examples for Synergy/DE products.                                                                                                                 |
| PS      | Professional Series Development Environment | Includes Synergy DBL, Synergy DBMS, UI Toolkit, Repository, and ReportWriter.                                                                              |
| RW      | ReportWriter                                | Includes ReportWriter and the ReportWriter runtime.                                                                                                        |
| SC      | Files for shared installation               | Includes the files that will enable you to install Synergy/DE Client on client machines to access a shared Synergy/DE installation on this server machine. |
| XS      | xfSeries                                    | Includes xfServer and xfServerPlus.                                                                                                                        |
