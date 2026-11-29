# PC Tuned

*Keep your PC in tune.* By **Alireza Rajabi (AR)**

<img src="img/pc-helper-robot.png" width="96" align="right" alt="PC Tuned robot icon">

**A friendly Windows app that checks, cleans and speeds up a PC with one click. It's safe, and every change can be undone.**
It greets you by name, shows a health score, and does the boring maintenance work that people usually
do one step at a time.

**[Download for Windows](download/PC-Tuned-Setup.zip)**
Version 6.7 for Windows 10 and 11. It's free, has no ads and works offline.

## Why I built it

Keeping a Windows PC healthy means visiting ten different places: temporary folders, startup apps,
storage settings, Windows Update, disk tools, repair commands. Most "optimizer" apps promise miracles,
run in the background and change things you can't undo. I wanted the opposite: one honest app that does
the useful work, explains what it did with real numbers, and never touches personal files or backups.

## What it does

- **BOOST MY PC**: One click cleans junk, runs SSD TRIM, refreshes the network cache and re-checks health,
  then shows a before-and-after report (free space, memory in use, health score)
- **Health score and tips**: Free space, memory, uptime, pending updates, startup load and battery wear
- **Your drives**: One short line per drive with a free space bar, and C: is always first. A USB stick shows up as soon as you plug it in and can be ejected safely.
- **Cleaner**: Temporary files, browser cache (passwords and logins stay), thumbnail and shader caches,
  error reports, old Windows Update downloads; each with its size before you clean
- **Startup apps**: On/off switches with the RAM each app is using; apps that are safe to turn off are marked
- **Memory and power**: The heaviest apps with honest advice for each (keep, safe to close, or turn off at startup), closed politely so they can offer to save, Power Mode,
  and a read-only view of virtual memory
- **USB format**: FAT32 for copiers, printers, cars and TVs; exFAT for big files, cameras and Mac; NTFS for Windows and backups. A drive with files on it needs its letter typed before it can be erased
- **Health check**: Defender, Firewall, BitLocker, Recovery Environment, system backup, SSD health,
  TRIM, battery health and last update, plus Windows' own DISM and SFC repair
- **Big files**: Finds the largest files in your folders or on any drive (D:, USB and others); it never deletes them
- **About page**: Reached from the menu or by clicking the animated AR logo
- **Undo changes and history**: Every setting it changes can be put back; everything it does is logged
- **Pause and Stop** for every long task, light and dark modes, eight color themes from the AR palette

## Safety first

PC Tuned **never** touches Documents, Desktop, Downloads, Pictures, OneDrive, browser passwords or cookies,
the `WindowsImageBackup` folder, external drives, BitLocker, Defender, Firewall, Windows Update settings,
BCD/EFI or recovery partitions. It never turns off the page file, never defragments an SSD,
and never "cleans" Windows' memory cache (that cache makes a PC faster). A drive that holds a Windows backup
or BitLocker is locked in the USB tool and can't be formatted.

It only runs when you open it. Nothing stays in the background, and it sends nothing anywhere.

## How it is built

| Area | Approach |
|---|---|
| App | PowerShell 5.1 with a WPF interface, built into every Windows 10 and 11 PC, so there's nothing extra to install |
| Installer | A single `.exe` written in Go with an admin manifest: one permission prompt, then the app opens |
| Cleaning | Deletes only inside a list of known cache folders; a guard rejects any other path; links are never followed |
| Startup | The same `StartupApproved` switches Task Manager uses, so every change is reversible |
| Health | CIM/WMI, Storage cmdlets, `reagentc`, `fsutil`, DISM and SFC, all built into Windows |
| Design | Readability is calculated, not guessed: every text color is checked against WCAG 4.5:1 and adjusted for each theme |
| Privacy | Local only: no internet, no telemetry, no ads |

## Code samples

Short excerpts that show the approach.

**A safety guard on every delete.** Nothing outside a known cache location can be removed,
and personal folders are refused by name.

```powershell
$Forbidden = @('WindowsImageBackup', '\Documents', '\Desktop', '\Downloads', '\Pictures', '\OneDrive', 'Login Data', 'Cookies')
function Test-SafePath([string]$p) {
    if (-not $p.StartsWith('C:\', [StringComparison]::OrdinalIgnoreCase)) { return $false }
    foreach ($f in $Forbidden) { if ($p -like "*$f*") { return $false } }
    return $true
}
```

**Readable in every theme.** Before a theme is applied, each text color is moved toward black or white
until it reaches the WCAG contrast ratio against its background.

```powershell
function Fit-Contrast([string]$fg, [string]$bg, [string]$toward, [double]$min) {
    $c = $fg
    for ($i = 1; $i -le 20 -and (Get-Contrast $c $bg) -lt $min; $i++) { $c = Mix-Color $toward $fg ($i * 0.05) }
    return $c
}
```

## Install

1. Download **[PC-Tuned-Setup.zip](download/PC-Tuned-Setup.zip)** and open it.
2. Run **Install PC Tuned** and click **Yes** once.
3. The app opens and its icon appears on your Desktop and in the Start menu.

The installer isn't code-signed yet, so the first time Windows may say "Windows protected your PC".
If it does, click **More info** and then **Run anyway**. To remove it, use **Uninstall PC Tuned** in the Start menu or in Settings.

---

Made with ❤ by **Alireza Rajabi**. Questions or ideas? [support@bizkonic.com](mailto:support@bizkonic.com)
