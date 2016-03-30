## Installation

To install Azure Automation connector for SCSM download AAConnector-*.zip from [releases page](https://github.com/jurepurgar/aa-scsm-connector/releases). Usage of the latest release is recommended. Unzip the archive to your SCSM management server and run install.ps1 script from an elevated PowerShell. 

The script will import PurgarNET.AAConnector.Library management pack bundle and copy dlls used by workflows to SCSM install directory (usually: C\Program Files\Microsoft System Center 2012 R2\Service Manager).

## Upgrade

Upgrade process is the same as installation process, the installation script will check management pack and dll versions and perform necessary tasks. If script needs to copy new dlls, you will be prompted to allow HealthService restart durring upgrade.
