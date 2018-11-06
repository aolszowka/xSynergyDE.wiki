In order to use Powershell DSC's MsiPackage ([Powershell DSC: MsiPackage](https://github.com/PowerShell/PSDscResources#msipackage)) you must have an MSI Package.

Unfortunately, as of this writing, the Synergy Runtime Installers are InstallShield Wrapped MSI's therefore you MUST extract them.

Thankfully due to the design of InstallShield their installer MUST Extract the MSI, this is generally extracted to `%TEMP%\Synergex\` the exact location depends on the installers being used:

| Installer | Location |
|-----------|----------|
| 101SDE    | `%TEMP%\Synergex\SDE`      |
| 104SDE    | `%TEMP%\Synergex\SDE64`    |

Squirreling off these installers will allow you to move on to the next step.

Unfortunately the MSI will be an "extracted" one that utilizes Windows Installer's CAB Feature. This will cause problems later on when you go to automate the install.
