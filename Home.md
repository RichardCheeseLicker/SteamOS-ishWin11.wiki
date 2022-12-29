# Welcome

> I’ll be updating this as I discover stuff. So, might be worth the bookmark!

**This is a guide that I hope will get you as close to the SteamOS experience as possible and also give you the best Windows experience possible.**

_This should all work with windows 10... but I haven't tested that..._

> This is not a guide about how to setup Windows 11, that's been extensively covered in many articles, such as these two:
> 
> * https://github.com/baldsealion/Steamdeck-Ultimate-Windows11-Guide/wiki
> * https://www.reviewed.com/laptops/features/how-install-windows-steam-deck
> 
> If you're following those guides, you may need one of these tools -- which one you use will depend on the guide you use:
> * [Rufus](https://rufus.ie/en/)
> * [WinToUSB](https://www.easyuefi.com/wintousb/)
> * [Windows Media Creation Tool](https://support.microsoft.com/en-us/windows/create-installation-media-for-windows-99a58364-8c02-206f-aa6f-40c3b507420d)
> * [Windows 11 ISO](https://www.google.com/search?q=windows+iso)

Okay, let’s get started…

# The Boring Stuff - Drivers and Essentials

> [Most of the initial set-up portion of this section is covered in the Ultimate Win 11 Guide](https://github.com/baldsealion/Steamdeck-Ultimate-Windows11-Guide/wiki/1.0-Getting-Started)

We’re going to need to install Valve’s official Windows Drivers before we do anything else.

### [Steamdeck Windows Drivers](https://help.steampowered.com/en/faqs/view/6121-ECCD-D643-BAA8)

You’re not going to get very far without them…

### Cut the bloat

Window also comes with a lot of unnecessary bloat. We can take care of that with the following tool.

* [Windows 11 Debloater](https://www.majorgeeks.com/files/details/windows_11_debloater.html) - I suggest just enabling the recommended tweaks. Otherwise you can specify which tweaks you want in the tabs and then running the script in the output section.
  * The above also runs this [O&O ShutUp10++ Anti-Spy Tool](https://www.oo-software.com/en/shutup10). Control your privacy and how much data you’re willing to share.
* [Bulk Crap Uninstaller](https://www.bcuninstaller.com/)
* While that does it thing, you might want to check out the [“Awesome Windows 11 Repository”](https://github.com/awesome-windows11)

### Using Package Managers to Get Set-up Quickly

These let you pick and choose the stuff you want to install quickly! Which one you use is down to preference and what apps are available.

* [Winstall](https://winstall.app/)
* [Ninite](https://ninite.com/)
* [Chocolatey](https://chocolatey.org/)
* [ChrisTitusTech’s WinUtil](https://github.com/ChrisTitusTech/winutil)

### Security

> [Check out privacytools.io](privacytools.io) if you’re keen on protecting your privacy.

Provided you don't do anything wacky, or go on super sketchy sites, the following set-up should work fine:

* [Turn on Microsoft Defender](https://learn.microsoft.com/en-us/mem/intune/user-help/turn-on-defender-windows)
* [Turn on Windows Firewall](https://learn.microsoft.com/en-us/mem/intune/user-help/you-need-to-enable-defender-firewall-windows)

Utilise common-sense and you should live a mostly malware free life.

It doesn’t hurt to have a virus scanner though, I recommend one of the following two in terms of ease-of-use and functionality, but everyone will have their own preference:

* [MalwareBytes](https://www.malwarebytes.com/)
* [BitDefender](https://www.bitdefender.co.uk/)

### Enabling TRIM - ADVANCED USERS ONLY

**PROCEEED WITH CAUTION! DO NOT ENABLE TRIM ON THE SD CARD!**

For SSD efficiency and to increase the lifespan, you may want to Enable TRIM.

[What the hell is TRIM?](https://uk.crucial.com/articles/about-ssd/what-is-trim)

If you're asking the above question, then you should carefully read the above before you do the below.

**Check if TRIM is enabled:**

* Click on Windows icon and type "cmd"
* Right-click "Command Prompt" and choose "Run as administrator".
* Enter the following command:
* fsutil behavior query DisableDeleteNotify
* PowerShell
* Hit enter. Results explained below:

`DisableDeleteNotify = 1, TRIM is currently disabled on your device.`

`DisableDeleteNotify = 0, the TRIM support is enabled on your SSD.`

**Enable TRIM**

Run command prompt as admin, type the following and hit enter:

`fsutil behavior set DisableDeleteNotify 0`

Run `fsutil behavior query DisableDeleteNotify` to check it’s working.

### A Manual Approach to Getting Up and Running

Here’s some of the main essentials that apps may ask you to install sometime in the future.

* [.NET 6.0.8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/6.0#runtime-desktop-6.0.8)
* [Microsoft Edge WebView2 Runtime](https://go.microsoft.com/fwlink/p/?LinkId=2124703)
* [Visual C Runtimes All in One](https://www.techpowerup.com/download/visual-c-redistributable-runtime-package-all-in-one/)
* [DirectX](https://www.microsoft.com/en-gb/download/details.aspx?id=35)

# Tweaks / Customisation Tools to Try Out

You’ll notice that Windows doesn’t behave in the same way that SteamOS does, some of these tools will help you get closer to a similar experience.

### [Microsoft PowerToys](https://github.com/microsoft/PowerToys/releases/tag/v0.65.0)

I don't know how ANYONE uses Windows without this...

It also installs the following:

* [.NET 6.0.8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/6.0#runtime-desktop-6.0.8)
* [Microsoft Edge WebView2 Runtime](https://go.microsoft.com/fwlink/p/?LinkId=2124703)
* [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist#visual-studio-2015-2017-2019-and-2022)

### [Win Aero Tweaker](https://winaerotweaker.com/)

Too many customization tools to list! Also helps get rid of some of the Windows bloat and turn off some of the more annoying features.

### Some other tweaks

* [Search Deflector](https://github.com/spikespaz/search-deflector) - Search the web using the start-menu
* [Path Copy Copy](https://pathcopycopy.github.io/) - Lets you copy the current path in the context menu (right click) — I’m pretty sure I activated something similar in WinAeroTweaker.
* [Don’t forget to check out the tweaks in the ultimate Windows guide too](https://github.com/baldsealion/Steamdeck-Ultimate-Windows11-Guide/wiki/1.2-Windows-OS-Tweaks)
  * [And the QOL improvements too](https://github.com/baldsealion/Steamdeck-Ultimate-Windows11-Guide/wiki/1.7-Quality-of-Life-Improvements)

### Zip tools

* [7Zip - imo the best archive tool](https://www.7-zip.org/)
* [Nanazip](https://github.com/M2Team/NanaZip) - a more modern-like fork of 7-zip.
  * Thanks to /u/[nightmareanatomy](https://reddit.com/r/WindowsOnDeck/comments/zxssoz/_/j22k4yn/?context=1) for bringing this one to my attention.

### Password Managers

Save yourself the trouble of having to type in login details to the game clients you have installed. Copy and paste them, or auto-fill them instead!

* [Bitwarden - password manager](https://bitwarden.com/)
* [1Password is also great](https://1password.com/)
* [KeepassXC](https://keepassxc.org/) - this application is free, but not as user friendly as the above two. 

### [Bleachbit](https://www.bleachbit.org/) - Keep your system clean

### [WSL 2.0](https://learn.microsoft.com/en-us/windows/wsl/install) - Linux on Windows

Install a Linux distribution on Windows so you can run Linux applications

* [Windows Subsystem for Linux](https://www.microsoft.com/store/productId/9P9TQF7MRM4R) - Microsoft Store
* [Guide on running Linux on Windows](https://learn.microsoft.com/en-us/cpp/porting/porting-from-unix-to-win32?view=msvc-170)

### Media Player

* [VLC Player - practically plays any media you throw at it](https://www.videolan.org/)
* [Notepad++](https://notepad-plus-plus.org/) - Because Notepad is just okay...
* [ThisIsWin11](https://github.com/builtbybel/ThisIsWin11) - Another customization tool
* [VMware Player](https://www.vmware.com/uk/products/workstation-player.html) - Run a virtual machine. Not sure how well a Steamdeck will handle it...
* [VirtualBox](https://www.virtualbox.org/) - an alternative
* [Linux Reader](https://www.diskinternals.com/linux-reader/) - Access your Linux drive in read-only mode
* [O&O Shut Up!](https://www.oo-software.com/en/shutup10) - Let's you turn off a bunch of telemetry stuff that's loaded into Windows
* [Taskbar X](https://chrisandriessen.nl/taskbarx) - Change the position and look of the taskbar
* [TreeSize](https://www.jam-software.com/treesize_free) - See what's taking up space
* [Git for Windows](https://gitforwindows.org/)
* [JDownloader - Download manager, let's you add stuff to the queue from almost anywhere](https://jdownloader.org/)
* There are plenty of threads on Reddit about apps that people can't live without on Windows:
  * https://www.reddit.com/r/software/comments/plgy48/what_i_doinstall_on_every_windows_pc_software/
  * https://www.reddit.com/r/windows/comments/sfw8ca/must_have_appsprograms/
  * https://www.reddit.com/r/Windows10/comments/mocvwp/lets_talk_about_must_have_applications_that_you/

### Browsers and Extensions

* [Augmented Steam - Best Browser-based Steam Extension](https://augmentedsteam.com/)
* [Librewolf - a privacy focused Firefox fork](https://librewolf.net/)
* [Brave Browers - if you prefer a more Chrome like experience](https://brave.com/)
* Otherwise [Chrome](https://www.google.com/intl/en_uk/chrome/) and [Firefox](https://www.mozilla.org/en-GB/firefox/new/) with one or more of the following tools is fine:
  * Choose one:
    * [Ublock Origin](https://chrome.google.com/webstore/detail/ublock-origin/cjpalhdlnbpafiamejdnhcphjbkeiagm?hl=en)
    * [Adguard](https://adguard.com/en/welcome.html?aid=33271)
  * [HTTPS Everywhere](https://www.eff.org/https-everywhere)
* Check out [weboasis](https://weboasis.app/) while you're at it. It's been my homepage for a long time now.
* Privacy focused search engines:
  * [Duckduckgo](https://duckduckgo.com/)
  * Metager](https://metager.org/)
  * [Brave Search](https://search.brave.com/)

### Email Apps

Got different email accounts that one-time codes are sent to? Then you probably don't want to waste time logging into different email accounts.

The inbuilt [Windows Mail and Calendar App](https://apps.microsoft.com/store/detail/mail-and-calendar/9WZDNCRFHVQM?hl=en-gb&gl=gb) lets you add several different email accounts for you to manage in one place. Alternatively, you can check out:

* [Thunderbird](https://www.thunderbird.net/en-GB/) - the interface leaves much to be desired. So you probably want to check out the Add-ons and themes to find something more appealing...
* [Mailbird](https://www.getmailbird.com/features/) - much more pleasant looking, although you might have to spend some money

# Let’s Turn Windows into SteamOS-ish

### [Steamdeck Tools Set-up](https://github.com/baldsealion/Steamdeck-Ultimate-Windows11-Guide/wiki/1.6-Steam-Deck-Tools-Setup)

### [New Controller Set-up](https://github.com/baldsealion/Steamdeck-Ultimate-Windows11-Guide/wiki/1.4-(New)-Controller-Setup)

### Get the Steamdeck UI on Windows

Replace the crappy Big Picture Mode with the sexy SteamDeck UI you know well and love:

* Open Steam
* Click on the Steam Menu (top left)
* Click on Settings
* In the account section find "beta participation"
* Click on change
* Choose "Steam Beta Update"
* Click okay
* Restart steam and update (if it doesn't do it automatically
* Create a Steam desktop shortcut - if you don't already have one
* In the target section, add "-gamepadui" after the quotes. Should look like the below:
  * `e.g. "C:\Program Files (x86)\Steam\steam.exe" -gamepadui`

### Enable touch keyboard when no other keyboard is connected

> [Already covered here](https://github.com/baldsealion/Steamdeck-Ultimate-Windows11-Guide/wiki/1.2-Windows-OS-Tweaks)

* Click the Windows icon
* Type “touch keyboard settings”
* Tick the “Show the touch keyboard when no keyboard is attached” option
* Alternatively:
* Windows icon
* Settings
* Search for “touch keyboard settings”
* Tick the “Show the touch keyboard when no keyboard is attached” option

### [WinCornerX](https://www.maketecheasier.com/get-hot-corners-windows-10/) - Hotcorners on Windows

If you miss the feature of hovering on the top left to bring up the activities menus. Simple set the top left corner to “All Windows”. I also recommend going into the advanced settings and changing the global time to something between 5 and 10.

### [Playnite](https://playnite.link/)

> [Don't forget to check out the add-ons!](https://playnite.link/addons.html)

Want an epic game library manager where EVERYTHING is in one place, from games you've installed, emulators, roms to games you have access to, but haven't installed? Well now you have one!

Individual game clients:

* [Steam](https://store.steampowered.com/about/)
* [Epic Games Launcher](https://store.epicgames.com/en-US/download)
* [EA App](https://www.ea.com/ea-app)
* [GOG Galaxy](https://www.gog.com/galaxy) - not all too different from Playnite
* [Ubisoft Connect](https://ubisoftconnect.com/en-GB/)
* [Xbox App](https://www.xbox.com/en-AU/apps/xbox-app-for-pc) - integrates with Xbox Game Pass - so you can access the entire catalogue.
* Cloud gaming services to check out:
  * [Xbox Cloud Gaming](https://www.xbox.com/en-us/play)
  * [PlayStation Plus Game Streams](https://www.playstation.com/en-gb/support/subscriptions/ps-plus-pc/) - formerly "PS Now"
  * [GeForce Now](https://www.nvidia.com/en-us/geforce-now/)

# Emudeck replacement: [RetroBat](https://github.com/kaylh/RetroBat)

It utilises [EmulationStation.](https://emulationstation.org/)

Alternatively, individually installing these should cover all bases:

* [Retroarch](https://www.retroarch.com/) - should cover essentially all emulators except some of the below.
* [PPSSPP](https://www.ppsspp.org/) - PSP emu
* [PCSX2](https://pcsx2.net/) - PS2 emu
* [RPCS3](https://rpcs3.net/) - PS3 emu
* [Vita3K](https://vita3k.org/) - PS Vita emu
* [Xemu](https://xemu.app/) - Xbox emu
* [Dolphin](https://dolphin-emu.org/) - Gamecube / Wii

You'll have to find the BIOS and Roms yourself, I'm afraid!

