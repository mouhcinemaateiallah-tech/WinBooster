![WinBooster Pro: find out what makes your games stutter](images/banner.png)

WinBooster Pro is a free Windows app for people who play games. It watches a game while you play, tells you what made it stutter, and keeps your other apps out of the way. It also has the usual tools in one place: Windows tweaks, sensors, fan and GPU control, drivers, cleaning and repairs.

### [Download WinBooster](https://github.com/mouhcinemaateiallah-tech/WinBooster/releases/latest)

Take **WinBooster-Setup** to install it, or **WinBooster-Portable** to unzip and run it. Windows 10 (1809 or newer) or Windows 11, 64-bit. Nothing else to install.

WinBooster is free. If it helps you, you can [support it](#support-winbooster).

## See what a stutter really was

![Result of one game: frames per second, stutters, and what each app cost](images/game-watch.png)

After a game you get the average and the slowest frames, every stutter on a timeline, and the cause: the graphics driver, a slow disk, a program that suddenly used the processor, or the game itself. Each cause is marked *Measured* or *Likely*, so you know how sure it is. A table shows what every app cost in CPU, GPU and memory. *(The picture shows sample data.)*

## Give the PC to the game

![Settings for apps in the background](images/background-apps.png)

When a game starts, WinBooster closes, pauses or slows down apps you don't need, and stops some Windows services. When you quit the game, they come back. Apps with a call or sound are never closed or paused, and you can choose what happens to each app yourself.

## 71 Windows tweaks that say what they do

![The list of Windows tweaks](images/tweaks.png)

Many tweaks on the internet do almost nothing. Here each one has an honest label, from **Real effect** to **Personal taste**, shows whether it's already on, and can be turned off again.

## Everything about your PC, live

![Dashboard with load, health and tweaks](images/dashboard.png)

- **Hardware:** temperatures, clocks and power, GPU clock and power limits, fan curves with heat protection
- **Benchmark:** a score for CPU, memory, disk and GPU, a stability test, and a live view of what limits your PC

![Live view of what limits the PC and how much power it uses](images/live.png)

- **Apps:** install or update 215 well-known apps through Microsoft's WinGet, and clean up after uninstalling
- **Drivers:** updates from Windows Update, problem devices, old leftovers, backups
- **Privacy and debloat:** telemetry, ads, Copilot and Recall, preinstalled apps
- **Cleaner, repairs, startup and services**, and a history of changes with undo

![Installing and updating apps](images/apps.png)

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
