# Recovering Corrupted .drawio Files in OneDrive (Microsoft 365)

## Problem

All `.drawio` files in OneDrive are corrupted. Previous versions of each file, available through SharePoint/OneDrive version history, open correctly.

## Option 1: Restore OneDrive to a point in time (quickest, all-or-nothing)

1. Go to OneDrive on the web.
2. Select the gear icon, then **Restore your OneDrive**.
3. Pick a time just before the corruption started.

This reverts every file in OneDrive to that time, not only `.drawio` files. Use it only if no other files need to keep changes made after that time. Work and school accounts can restore up to 30 days back by default.

## Option 2: Restore only the `.drawio` files with PowerShell (recommended if other files changed)

This script finds every `.drawio` file, selects the newest version created before the cutoff, and restores it. Each restore creates a new version, so the corrupted version stays in history.

### Prerequisites

- PowerShell 7 (`pwsh`). On macOS, install it with `brew install --cask powershell`. On Windows, use PowerShell 7 rather than Windows PowerShell 5.1.
- The PnP.PowerShell module: `Install-Module PnP.PowerShell -Scope CurrentUser`.
- An Entra ID app registration for interactive sign-in. Create one with `Register-PnPEntraIDAppForInteractiveLogin -ApplicationName "PnP" -Tenant YOURTENANT.onmicrosoft.com`, or find an existing one in the [Microsoft Entra admin center](https://entra.microsoft.com) under **Entra ID > App registrations**. Copy the **Application (client) ID** from the app's Overview page. Creating the app usually requires permission to register applications and grant consent. If you lack that permission, ask your Microsoft 365 administrator.

### Script

```powershell
Install-Module PnP.PowerShell -Scope CurrentUser

# Replace with your OneDrive URL, e.g. https://contoso-my.sharepoint.com/personal/you_contoso_com
$siteUrl = "https://YOURTENANT-my.sharepoint.com/personal/YOU_YOURTENANT_com"
$cutoff  = Get-Date "2026-12-02 09:00"   # a time before the corruption started

Connect-PnPOnline -Url $siteUrl -Interactive -ClientId "<your-app-client-id>"

$items = Get-PnPListItem -List "Documents" -PageSize 500 -Fields "FileRef","FileLeafRef" |
    Where-Object { $_["FileLeafRef"] -like "*.drawio" }

foreach ($item in $items) {
    $url = $item["FileRef"]
    $good = Get-PnPFileVersion -Url $url |
        Where-Object { $_.Created -lt $cutoff } |
        Sort-Object Created -Descending |
        Select-Object -First 1

    if ($good) {
        Write-Host "Restoring $url to version $($good.VersionLabel) ($($good.Created))"
        Restore-PnPFileVersion -Url $url -Identity $good.ID -Confirm:$false
    } else {
        Write-Host "No version before cutoff for $url"
    }
}
```

### Before running it

- Run `Get-Help Restore-PnPFileVersion -Full` to confirm the parameter names for your PnP version.
- Test on one file first and open it in draw.io to confirm it renders.
- Change `Documents` if your OneDrive stores these files in a different library.

## Option 2b: Save previous versions to a local folder outside OneDrive

Use this option if you want the recovered files in a local directory and not restored in OneDrive. The script leaves OneDrive unchanged. It downloads the newest version of each `.drawio` file created before the cutoff and keeps the folder structure.

This script is written for a macOS host running `pwsh`. It uses the same prerequisites as Option 2.

```powershell
$siteUrl = "https://YOURTENANT-my.sharepoint.com/personal/YOU_YOURTENANT_com"
$cutoff  = Get-Date "2026-12-02 09:00"
$dest    = "$HOME/Recovered-drawio"

if ($dest -match "OneDrive") { throw "Destination is inside a OneDrive folder: $dest" }

Connect-PnPOnline -Url $siteUrl -Interactive -ClientId "<your-app-client-id>"

$items = Get-PnPListItem -List "Documents" -PageSize 500 -Fields "FileRef","FileLeafRef" |
    Where-Object { $_["FileLeafRef"] -like "*.drawio" }

foreach ($item in $items) {
    $url = $item["FileRef"]
    $good = Get-PnPFileVersion -Url $url |
        Where-Object { $_.Created -lt $cutoff } |
        Sort-Object Created -Descending |
        Select-Object -First 1

    if (-not $good) {
        Write-Host "No version before cutoff for $url"
        continue
    }

    $rel    = $url -replace "^/personal/[^/]+/Documents/", ""
    $target = Join-Path $dest $rel
    New-Item -ItemType Directory -Force -Path (Split-Path $target) | Out-Null

    Write-Host "Saving version $($good.VersionLabel) of $url to $target"
    Get-PnPFile -Url $good.Url -Path $target -AsFile -Force
}
```

### Before running it

- **Keep the destination outside OneDrive.** Run `ls ~/Library/CloudStorage` to see your OneDrive folders. If OneDrive's "Back up Desktop & Documents" option is on, do not use `~/Desktop` or `~/Documents`, because files saved there sync back to OneDrive.
- **Test one file first.** Confirm that `Get-PnPFile` downloads from the version URL (`$good.Url`) on your tenant, then open the file in draw.io.
- **Check the `-Path` behavior.** Run `Get-Help Get-PnPFile -Full` to confirm that with `-AsFile`, `-Path` is the full file path.
- **Check the `Documents` library path.** The `-replace` line assumes the files are in the `Documents` library of your personal OneDrive. Change it if they are in a different library.

## Option 3: Check whether the problem is local

Before choosing a fix, check whether the corruption is only in the cloud or also on your PC:

- If the file is fine in the browser but broken locally, the problem is in sync or the local draw.io app. Restoring in the cloud may not be enough.
- Pause OneDrive sync while you work.
- Make sure the draw.io desktop app and the OneDrive client are up to date.

## Running PowerShell on macOS

PowerShell 7 runs natively on macOS, on both Apple silicon and Intel:

1. Install it with `brew install --cask powershell`, or download the `.pkg` from the PowerShell GitHub releases page.
2. Start it with `pwsh` in Terminal.
3. Install the module with `Install-Module PnP.PowerShell -Scope CurrentUser`.

Windows PowerShell 5.1 does not run on macOS. Use `pwsh` for this script. The `-Interactive` sign-in opens a browser window, and `Register-PnPEntraIDAppForInteractiveLogin` also runs from `pwsh` on macOS.
