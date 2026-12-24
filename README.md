![WinBooster Pro: find out what makes your games stutter](images/banner.png)

WinBooster Pro is a free Windows app for people who play games. It watches a game while you play, tells you what made it stutter, and keeps your other apps out of the way. It also has the usual tools in one place: Windows tweaks, sensors, fan and GPU control, drivers, cleaning and repairs.

### [Download WinBooster](https://github.com/mouhcinemaateiallah-tech/WinBooster/releases/latest)

Take **WinBooster-Setup** to install it, or **WinBooster-Portable** to unzip and run it. Windows 10 (1809 or newer) or Windows 11, 64-bit. Nothing else to install.

**[See all features](#all-features)**

WinBooster is free. If it helps you, you can [support it](#support-winbooster).

## See what a stutter really was

![Result of one game: frames per second, stutters, and what each app cost](images/game-watch.png)

After a game you get the average and the slowest frames, every stutter on a timeline, and the cause: the graphics driver, a slow disk, a program that suddenly used the processor, or the game itself. Each cause is marked *Measured* or *Likely*, so you know how sure it is. A table shows what every app cost in CPU, GPU and memory. *(The picture shows sample data.)*

## Give the PC to the game

![Settings for apps in the background](images/background-apps.png)

When a game starts, WinBooster closes, pauses or slows down apps you don't need, and stops some Windows services. When you quit the game, they come back. Apps with a call or sound are never closed or paused, and you can choose what happens to each app yourself.

## Windows tweaks that say what they do

![The list of Windows tweaks](images/tweaks.png)

Many tweaks on the internet do almost nothing. Here each one has an honest label, from **Real effect** to **Personal taste**, shows whether it's already on, and can be turned off again.

## All features

![Dashboard with load, health and tweaks](images/dashboard.png)

Jump to: [Games](#games) · [Benchmark and tests](#benchmark-and-tests) · [Windows tweaks](#windows-tweaks) · [Hardware](#hardware) · [Apps](#apps) · [Drivers](#drivers) · [Privacy and debloat](#privacy-and-debloat) · [Cleaning, startup and repairs](#cleaning-startup-and-repairs) · [Dashboard, health and undo](#dashboard-health-and-undo) · [The app itself](#the-app-itself)

### Games

- **Game Watch:** records a game from start to finish and shows average FPS, the slowest 1%, every stutter and the longest freeze
- **Cause of each stutter:** driver, disk, full memory, heat, another program or the game itself, with what to fix first
- **Cost per app:** CPU, GPU and memory use of every program while you played
- **Background apps:** choose *Automatic*, *Leave it alone*, *Slow it down*, *Pause it* or *Close it* for each app
- **Windows services:** search indexing, update downloads and similar work stop during the game and start again after it
- **Per game:** record and boost, boost only, or do nothing
- **Finds your games:** Steam, Epic Games, Ubisoft, EA, Battle.net, Riot, Rockstar, and games Windows has seen running
- **Graphics card per game:** high performance, power saving, or let Windows decide
- **Lag test:** shows how much your ping rises during downloads and uploads, gives a grade and says what helps
- **Profiles:** Competitive, Balanced and Quality set CPU boost, the power plan and the timer together

### Benchmark and tests

![Live view of what limits the PC and how much power it uses](images/live.png)

- **Benchmark:** about 3 minutes for CPU (one core and all cores), memory, disk and GPU, with a score, power and temperatures
- **Compare:** save runs, put two side by side, and see which changes you made in between
- **Stability test:** heavy load on CPU, memory and GPU with every result checked. It stops at the temperature you set
- **Live view:** what limits your PC right now (CPU, GPU, memory or a frame cap), and load on each CPU thread
- **Power use:** an estimate for the whole PC and what it costs, using your electricity price
- **Memory test:** a quick check that memory reads back what was written

### Windows tweaks

71 tweaks on Windows 10 and 68 on Windows 11. Turn them on one by one, take all the recommended ones, or use a preset. WinBooster remembers the old values, so you can undo them.

<details>
<summary><b>Show every tweak</b></summary>

**Gaming** (10)

| Tweak | What it does | Effect |
| --- | --- | --- |
| Give games more CPU time | Windows keeps 20% of the CPU for background tasks. This gives that time to the game you are playing. | Small effect |
| Raise game priority | Tells Windows to run games first when the CPU and graphics card are busy. | Small effect |
| Turn off Game DVR background recording | Stops Xbox Game Bar from recording in the background, which can cost frames. | Real effect |
| Turn on Game Mode | Windows Game Mode puts the game in front of background work. | Small effect |
| Turn off mouse acceleration | The pointer moves the same distance as your hand, at any speed. Better for aiming. | Real effect |
| Hardware GPU scheduling (HAGS) | Hardware-accelerated GPU scheduling. Can make frames smoother. Takes effect after a restart. | Small effect |
| Keep all CPU cores awake | Stops Windows putting CPU cores to sleep, so they don't need to wake up during a game. | Small effect |
| Use MSI mode for the graphics card | Lets the graphics card signal the CPU in a newer, quicker way (message-signaled interrupts). | Small effect |
| Turn off fullscreen optimizations | Games in fullscreen get the screen to themselves, which can lower input delay. | Small effect |
| Precise system timer (0.5 ms) | Makes the Windows timer tick more often. Can make games feel smoother; uses a little more power. | Small effect |

**Network** (9)

| Tweak | What it does | Effect |
| --- | --- | --- |
| Don't slow down network traffic | Stops Windows holding back network traffic while games and media play. | Small effect |
| Send game network data at once | Turns off the small wait Windows adds to group network packets. | Small effect |
| Tune network settings | Changes how Windows handles busy connections (CTCP and ECN) to keep traffic flowing. | Use with care |
| Don't share updates with other PCs | Windows Update stops uploading updates to other computers, so it doesn't use your upload while you play. | Real effect |
| Slow down update downloads in the background | Windows Update and the Store use at most 10% of your internet speed in the background, so they don't lag your game. | Real effect |
| No automatic Store app updates | Store apps don't download updates while you play. Open the Store and press Get updates now and then. | Real effect |
| DNS server | Choose Cloudflare, Google, Quad9 or AdGuard. Skips your router, so its blocking (like Pi-hole) stops. Doesn't lower ping in games. | Small effect |
| Downloads on this PC while you play | Makes downloads leave room for games. Run the lag test on the Gaming page before and after. | Small effect |
| Upload limit for this PC | Keeps room for games. Pick about half your upload speed. Also slows copying to home devices. | Small effect |

**System** (14)

| Tweak | What it does | Effect |
| --- | --- | --- |
| Don't slow down background apps | Stops Windows lowering the speed of launchers, Discord and anti-cheat running in the background. | Small effect |
| Ultimate Performance power plan | Switches to the hidden Windows power plan that keeps the CPU at full speed. Uses more power. | Small effect |
| Turn off automatic maintenance | Stops Windows starting its scheduled maintenance tasks while you use the PC. | Small effect |
| Steadier system clock | Changes two boot settings so the system clock ticks steadily. Takes effect after a restart. | Use with care |
| Run Windows services separately | Each background service runs on its own, so one stuck service can't freeze others. | Small effect |
| Keep Windows core files in memory | Keeps core Windows code in RAM instead of moving it to the disk. | Small effect |
| Turn off Fast Startup | Shutting down really restarts Windows and drivers next time. Fixes some driver problems, but starting takes a few seconds longer. | Small effect |
| Start my startup apps at once | Windows waits a moment before it opens startup apps. This removes the wait. | Small effect |
| No update restarts from 08:00 to 02:00 | Sets the active hours of Windows Update to 18 hours, the longest Windows allows. Updates still install. | Real effect |
| No drivers from Windows Update | Windows Update doesn't replace your drivers, such as the graphics driver. You then update drivers yourself. | Real effect |
| Show details while starting and shutting down | Windows tells you what it is doing instead of only Please wait. | Personal taste |
| Allow long file paths | Programs that support it can use paths longer than 260 characters. | Personal taste |
| Turn off Remote Assistance | Nobody can be invited to control this PC with Windows Remote Assistance. Other remote apps still work. | Real effect |
| Turn off hibernation | Frees several GB on the Windows drive. Hibernate and Fast Startup stop working; Sleep still works. | Real effect |

**Privacy** (20)

| Tweak | What it does | Effect |
| --- | --- | --- |
| Turn off Copilot and Recall | Turns off Windows Copilot and the Recall screen snapshots. | Real effect |
| Turn off diagnostic data | Stops the service that sends usage data to Microsoft. | Real effect |
| Block AI features and their data collection | Turns off Recall and the AI features and data collection in Office and Edge. | Real effect |
| No advertising ID | Apps can't use your Windows advertising ID to show you personal ads. | Real effect |
| No activity history | Windows doesn't keep a list of the apps and files you use, or send it to Microsoft. | Real effect |
| Block location for apps | Apps can't see where you are. Maps and weather apps then ask for a place. | Real effect |
| Don't track which apps I open | Windows stops counting the apps you start. The Most used list in Start stays empty. | Real effect |
| No personal tips from my usage | Microsoft doesn't use your diagnostic data for personal tips, ads and offers. | Real effect |
| Don't collect my typing | Windows doesn't learn from what you type and write by hand, or send samples of it. | Real effect |
| Hide my language list from websites | Websites can't read the list of languages set in Windows. | Small effect |
| No search history on this PC | Windows Search doesn't remember what you searched for. | Real effect |
| Don't send crash reports | When a program crashes, no report goes to Microsoft. | Real effect |
| No Store apps in the background (Windows 10) | Store apps only run while you use them. Alarms, Mail and similar apps then stay quiet while they are closed. | Real effect |
| Stop apps installing themselves | Windows doesn't add suggested games and apps on its own. | Real effect |
| Never ask for feedback | Windows doesn't ask what you think of it. | Small effect |
| No Windows tips | Turns off tips and suggestions that pop up while you use Windows. | Small effect |
| No suggested apps in Start | The Start menu doesn't show app ads. | Small effect |
| No suggestions in Settings | The Settings app doesn't show suggested content. | Small effect |
| No tips or ads on the lock screen | The lock screen shows only your picture and the time. | Small effect |
| No "finish setting up" screen | Windows doesn't ask you to finish setting up your PC after an update. | Small effect |

**Windows look** (19)

| Tweak | What it does | Effect |
| --- | --- | --- |
| Classic right-click menu (Windows 11) | Shows the full right-click menu at once, without "Show more options". | Personal taste |
| No web results in Start search | Start search only looks on this PC and doesn't send what you type to Bing. | Real effect |
| Show file extensions | File Explorer shows endings like .exe and .pdf, so a fake file is easier to spot. | Personal taste |
| Faster window animations | Turns off the minimize and resize animations so windows react at once. | Small effect |
| Faster right-click menus | Removes the short delay before menus open. | Small effect |
| Dark mode | Windows and apps use dark colors. | Personal taste |
| No see-through effects | The taskbar and Start menu use solid colors, which is a little less work for the graphics card. | Personal taste |
| Show hidden files | File Explorer also shows files and folders that are hidden. | Personal taste |
| Open File Explorer on This PC | File Explorer starts with your drives instead of recent files. | Personal taste |
| Hide recent files in File Explorer | Quick access no longer lists the files and folders you opened. | Personal taste |
| Show full details when copying | The copy window shows speed and time left right away. | Personal taste |
| Hide the search box on the taskbar | Makes room on the taskbar. You can still open Start and type. Shows after you sign in again. | Personal taste |
| Hide the Task View button | Win + Tab still opens Task View. | Personal taste |
| Hide news and weather on the taskbar (Windows 10) | Turns off News and interests, which also stops it loading in the background. Shows after you sign in again. | Small effect |
| Hide Meet Now (Windows 10) | Removes the Meet Now camera icon next to the clock. Shows after you sign in again. | Personal taste |
| Show seconds in the clock | The taskbar clock also shows seconds. Shows after you sign in again. | Personal taste |
| No Sticky Keys pop-up | Pressing Shift many times in a game no longer opens a Windows question. Also covers Filter Keys and Toggle Keys. | Real effect |
| Alt + Tab shows windows only | Browser tabs from Edge no longer fill the Alt + Tab list. | Personal taste |
| Don't minimize windows by shaking (Windows 10) | Moving a window quickly no longer minimizes all the others. | Personal taste |

</details>

### Hardware

- **Sensors:** temperatures, clocks, load, fan speeds, power and drive health. What you see depends on your PC
- **Processor:** boost mode, maximum speed and core parking. On AMD Ryzen, also suggested Curve Optimizer values to enter in the BIOS yourself
- **NVIDIA graphics cards:** core and memory clock, power limit, fan speed, power mode
- **Fans:** Silent, Balanced, Performance and Full speed presets, or your own curve, for NVIDIA cards and for motherboards that allow it
- **Heat protection:** fans go to 100% if the CPU or GPU reaches 85 °C
- **Tuning profiles:** save and load your settings. The state before each change is backed up
- **Power and timers:** power plan, USB and PCIe power saving, high-resolution timer, SSD TRIM
- **Memory:** details of each module, the programs using the most, and a button to free memory
- **Network adapter:** switch power saving and similar options
- **Hardware report:** saved as a text file. WinBooster also tells you if another tuning app is running

AMD and Intel graphics cards show sensors only. Tune them in the maker's own app.

### Apps

![Installing and updating apps](images/apps.png)

- **Install and update** 215 well-known apps through Microsoft's WinGet, one by one or all together
- **Uninstall + clean:** runs the normal uninstaller, then finds the files and registry entries left behind
- **Forced clean:** for programs that refuse to uninstall
- **Hardware tools:** graphics apps, runtimes and diagnostic tools picked for your PC

<details>
<summary><b>Show all 215 apps</b></summary>

- **Gaming** (27): Steam, Epic Games Launcher, GOG GALAXY, EA app, Ubisoft Connect, Battle.net, Rockstar Games Launcher, Amazon Games, Xbox, Minecraft Launcher, League of Legends (EUW), VALORANT (EU), Heroic Games Launcher, Playnite, Prism Launcher, CurseForge, Vortex, itch.io, GeForce NOW, Parsec, Moonlight, Sunshine, RetroArch, PCSX2, Dolphin, PPSSPP, Medal
- **Hardware** (30): MSI Afterburner, RivaTuner Statistics Server, HWiNFO, CPU-Z, HWMonitor, GPU-Z, NVCleanstall, ThrottleStop, Display Driver Uninstaller, Process Lasso, CapFrameX, Intel PresentMon, NVIDIA App, CrystalDiskInfo, CrystalDiskMark, FurMark 2, OCCT, AIDA64 Extreme, Fan Control, LatencyMon, Logitech G HUB, Corsair iCUE 5, Razer Synapse 4, SteelSeries GG, ASUS Armoury Crate, MSI Center, Elgato Stream Deck, OpenRGB, Intel Driver & Support Assistant, Cinebench R23
- **Browsers** (11): Google Chrome, Mozilla Firefox, Brave, Opera, Opera GX, Vivaldi, LibreWolf, Zen Browser, Floorp, Thorium, Tor Browser
- **Communication** (12): Discord, Telegram, WhatsApp, Signal, Slack, Microsoft Teams, Zoom, Thunderbird, Proton Mail, TeamSpeak 3, Vesktop, Viber
- **Media** (17): VLC, MPC-HC, PotPlayer, mpv.net, Spotify, iTunes, Plex, Kodi, Stremio, OBS Studio, Streamlabs Desktop, HandBrake, LosslessCut, K-Lite Codec Pack Mega, ShareX, ImageGlass, IrfanView
- **Audio** (5): Audacity, foobar2000, Voicemeeter Banana, Elgato Wave Link, EarTrumpet
- **Creative** (12): GIMP, Krita, Inkscape, Paint.NET, Blender, Kdenlive, Shotcut, Affinity, Figma, Canva, Adobe Creative Cloud, Upscayl
- **Developer** (22): VS Code, Visual Studio 2022 Community, Git, GitHub Desktop, Node.js LTS, Python 3.13, Docker Desktop, IntelliJ IDEA Community, Postman, Notepad++, Windows Terminal, PowerShell 7, Unity Hub, Godot Engine, Neovim, Oh My Posh, Sublime Text, Cursor, .NET SDK 9, Ollama, LM Studio, FFmpeg
- **Utilities** (28): PowerToys, Everything, WizTree, Rufus, Ventoy, System Informer, Autoruns, Process Explorer, Flow Launcher, AutoHotkey, Rainmeter, qBittorrent, Revo Uninstaller, BCUninstaller, UniGetUI, BleachBit, StartAllBack, Windhawk, ExplorerPatcher, 7-Zip, NanaZip, WinRAR, PeaZip, Ditto, QuickLook, TranslucentTB, LocalSend, O&O ShutUp10++
- **Security** (14): Malwarebytes, AdwCleaner, ESET NOD32, Bitwarden, KeePassXC, 1Password, Proton Pass, Proton VPN, Cloudflare WARP, Mullvad VPN, NordVPN, AdGuard, VeraCrypt, Portmaster
- **Documents** (13): LibreOffice, ONLYOFFICE, WPS Office, Adobe Acrobat Reader, SumatraPDF, PDF24 Creator, Notion, Obsidian, Evernote, Joplin, Zotero, calibre, Anki
- **Network** (13): AnyDesk, TeamViewer, Tailscale, PuTTY, WinSCP, Advanced IP Scanner, Wireshark, Speedtest by Ookla, Google Drive, Dropbox, iCloud, MEGA, Proton Drive
- **Runtimes** (11): Visual C++ All-in-One, Visual C++ 2015-2022 (x64), Visual C++ 2015-2022 (x86), .NET Desktop Runtime 10, .NET Desktop Runtime 9, .NET Desktop Runtime 8, DirectX End-User Runtime, XNA Framework 4.0, Java 21 (Temurin), Java 8 (Temurin), WebView2 Runtime

</details>

### Drivers

- **Updates** from Windows Update, signed by Microsoft
- **Devices:** find the ones with a problem, turn a device off, or uninstall its driver
- **Cleanup:** remove old driver versions and devices that are no longer connected
- **Backups:** save every third-party driver. A backup is also made before an update or uninstall

### Privacy and debloat

- **Telemetry** off with one button
- **Preinstalled apps:** remove the ones you don't use, such as Cortana, Clipchamp, Solitaire or Candy Crush
- **More in Windows tweaks:** Copilot and Recall, advertising ID, activity history, typing data, tips and ads

### Cleaning, startup and repairs

- **Disk cleaner:** temporary files, shader cache, Windows Update downloads, crash reports, Recycle Bin. You see the size first and pick what goes
- **Startup apps, services and scheduled tasks:** see what they are and turn off what you don't need
- **Repairs:** damaged Windows files (SFC and DISM), Windows Update, network, Explorer, and old update files

### Dashboard, health and undo

- **Dashboard:** live load and temperatures, presets, ping test and shortcuts
- **System health:** antivirus, firewall, Secure Boot, TPM, drive health, free space, updates and device errors, with a score and what to do next
- **Boost:** checks your PC and suggests changes. Nothing changes until you press Apply
- **Restore points:** made from the Dashboard
- **Change history:** settings WinBooster changed, with the earlier value. Undo one or all
- **Event log:** what the app did and whether it worked

### The app itself

- Updates itself, and you can turn that off
- Can start with Windows and wait next to the clock for your next game
- Installer or portable version
- Free, with no ads and no account

## Good to know

**Windows may warn you on the first start.** The app isn't code-signed yet, so SmartScreen can say "Windows protected your PC". Click *More info*, then *Run anyway*. To check your download first, compare it with `SHA256SUMS.txt` on the release page:

```powershell
Get-FileHash .\WinBooster-Setup-1.13.1.exe
```

**Online games and anti-cheat.** WinBooster never changes a game or its memory. Games where it finds an anti-cheat are not recorded unless you choose it; only your other apps are handled. No tool can promise what an anti-cheat will do, so for a very strict game, exit WinBooster first.

**Administrator rights** are needed for system tweaks, recording frames, stopping services and some sensors. Without them the app opens in a limited mode.

**CPU temperature** needs the free PawnIO driver on many PCs. WinBooster asks before installing it.

**Make a restore point first.** The button is on the Dashboard. Tweaks can be undone, but deleted files and removed apps don't come back by themselves. GPU and fan tuning is at your own risk.

**Tested on** Windows 10 22H2 with an AMD processor and an NVIDIA card. Other PCs should work, and reports are welcome.

## Updates

WinBooster looks for a new version on this page when it starts and every 6 hours. It checks the SHA-256 of the download before installing it, and waits until your game is over. You can turn this off in Settings.

## Privacy

No account, no ads, and nothing about you or your PC is sent to us. The app only goes online for things you can see: updates from GitHub, WinGet and Windows Update, and the network test (Cloudflare) when you start it.

## Problems and ideas

[Open an issue](https://github.com/mouhcinemaateiallah-tech/WinBooster/issues) and say which Windows version, processor and graphics card you have.

## Support WinBooster

WinBooster is made by one person. Every feature is free, there are no ads, and a tip doesn't unlock anything. If it fixed a stutter or saved you some time, a tip helps me keep improving it.

<a href="https://ko-fi.com/mouhcinema"><img src="images/support.png" width="240" alt="Leave a tip on Ko-fi"></a>

You choose the amount, and you pay on Ko-fi's page.

No money to spare? These help just as much:

- **Star this page** so more people find it.
- **Tell a friend** whose games stutter.
- [**Report a problem or share an idea**](https://github.com/mouhcinemaateiallah-tech/WinBooster/issues), with your Windows version, processor and graphics card.

## Licence

Free to use. The source code isn't public. The open-source libraries inside are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). Game, app and company names belong to their owners; WinBooster isn't connected to them.
