# MAAD-AF Wiki

This folder is a repo-local wiki for understanding how MAAD-AF is put together and how to operate it safely on a new host.

It is organised around the questions that come up most often when changing or testing the tool:

- [Execution-Flow](https://github.com/dancrossley/MAAD-AF/wiki/Execution-Flow)
- [Authentication and Access](https://github.com/dancrossley/MAAD-AF/wiki/Authentication-and-Access)
- [Feature to Session Matrix](https://github.com/dancrossley/MAAD-AF/wiki/MAAD-Feature-to-Entra-M365-Session-Matrix)
- [Testing and Safety Notes](https://github.com/dancrossley/MAAD-AF/wiki/Testing-&-Safety-Notes)

## What This Wiki Covers

- how MAAD-AF starts and loads its code
- how the menu dispatches feature functions
- why there are multiple access options in the `Access` menu
- which features depend on which service session

## Getting Started

Clone the repository, open an elevated Windows PowerShell 5.1 session, and launch the tool:

```powershell
git clone https://github.com/dancrossley/MAAD-AF.git
cd .\MAAD-AF
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\MAAD_Attack.ps1
```

On first launch, MAAD-VF checks for and installs the required Entra, Graph, Exchange, Teams, SharePoint, and compliance modules.

## Environment Hygiene

Ideally start with a clean Windows VM snapshot. If that is not possible, clean the PowerShell environment before each operator run:

1. Close all Windows Terminal and PowerShell windows that were previously used for MAAD.
2. Open one fresh elevated Windows PowerShell 5.1 session.
3. Confirm no old modules are already loaded:

```powershell
Get-Module Microsoft.Graph*,Microsoft.Entra*,Az*,ExchangeOnlineManagement,MicrosoftTeams,PnP.PowerShell
```

4. If you suspect old Graph versions persist, list installed versions first:

```powershell
Get-InstalledModule Microsoft.Graph.Authentication -AllVersions | Sort Version
Get-InstalledModule Microsoft.Graph.Users -AllVersions | Sort Version
Get-InstalledModule Microsoft.Graph.Groups -AllVersions | Sort Version
Get-InstalledModule Microsoft.Graph.Applications -AllVersions | Sort Version
Get-InstalledModule Microsoft.Graph.Identity.SignIns -AllVersions | Sort Version
```

5. If more than one version is installed for any of the modules above, remove the older versions explicitly. Replace `2.6.1` below with the older version you want to remove:

```powershell
Uninstall-Module Microsoft.Graph.Authentication -RequiredVersion 2.6.1 -Force
Uninstall-Module Microsoft.Graph.Users -RequiredVersion 2.6.1 -Force
Uninstall-Module Microsoft.Graph.Groups -RequiredVersion 2.6.1 -Force
Uninstall-Module Microsoft.Graph.Applications -RequiredVersion 2.6.1 -Force
Uninstall-Module Microsoft.Graph.Identity.SignIns -RequiredVersion 2.6.1 -Force
```

6. If PowerShell says a module is currently in use, close all PowerShell and Windows Terminal sessions, open one new elevated Windows PowerShell 5.1 session, and retry the uninstall command.

7. If `Uninstall-Module` does not remove the old version cleanly, confirm the installed paths and remove only the stale version folder:

```powershell
Get-Module -ListAvailable Microsoft.Graph.Authentication,Microsoft.Graph.Users,Microsoft.Graph.Groups,Microsoft.Graph.Applications,Microsoft.Graph.Identity.SignIns |
    Sort Name,Version |
    Select Name,Version,Path
```

Then remove the specific old folder that still exists, for example:

```powershell
Remove-Item 'C:\Program Files\WindowsPowerShell\Modules\Microsoft.Graph.Authentication\2.6.1' -Recurse -Force
Remove-Item 'C:\Program Files\WindowsPowerShell\Modules\Microsoft.Graph.Users\2.6.1' -Recurse -Force
Remove-Item 'C:\Program Files\WindowsPowerShell\Modules\Microsoft.Graph.Groups\2.6.1' -Recurse -Force
Remove-Item 'C:\Program Files\WindowsPowerShell\Modules\Microsoft.Graph.Applications\2.6.1' -Recurse -Force
Remove-Item 'C:\Program Files\WindowsPowerShell\Modules\Microsoft.Graph.Identity.SignIns\2.6.1' -Recurse -Force
```

8. Rerun the `Get-InstalledModule ... -AllVersions` commands and confirm only the intended version remains for each module.

9. Relaunch MAAD-VF from that same fresh session.

If the environment has been heavily used for previous auth or module troubleshooting, a reboot is often faster and safer than trying to clean up partially loaded assemblies in-place.
