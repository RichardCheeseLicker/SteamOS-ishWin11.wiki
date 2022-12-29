# Welcome

> I’ll be updating this as I discover stuff. So, might be worth the bookmark!

**This is a guide that I hope will get you as close to the SteamOS experience as possible and also give you the best Windows experience possible.**

_This should all work with windows 10... but I haven't tested that..._

> This is not a guide about how to setup Windows 11, that's been extensively covered in many articles, such as these two:
> 
> https://github.com/baldsealion/Steamdeck-Ultimate-Windows11-Guide/wiki
> 
> https://www.reviewed.com/laptops/features/how-install-windows-steam-deck
> 
> If you're following those guides, you may need one of these tools -- which one you use will depend on the guide you use:

> * [Rufus](https://rufus.ie/en/)
> * [WinToUSB](https://www.easyuefi.com/wintousb/)
> * [Windows Media Creation Tool](https://support.microsoft.com/en-us/windows/create-installation-media-for-windows-99a58364-8c02-206f-aa6f-40c3b507420d)
> * [Windows 11 ISO](https://www.google.com/search?q=windows+iso)

Okay, let’s get started…

# The Boring Stuff - Drivers and Essentials

We’re going to need to install Valve’s official Windows Drivers before we do anything else.

### [Steamdeck Windows Drivers](https://help.steampowered.com/en/faqs/view/6121-ECCD-D643-BAA8)

You’re not going to get very far without them…

### Cut the bloat

Covered here: https://github.com/baldsealion/Steamdeck-Ultimate-Windows11-Guide/wiki/1.2-Windows-OS-Tweaks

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

### A Manual Approach to Getting Up and Running

Here’s some of the main essentials that apps may ask you to install sometime in the future.

This guide covers all of it in-depth: https://github.com/baldsealion/Steamdeck-Ultimate-Windows11-Guide/wiki

* [.NET 6.0.8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/6.0#runtime-desktop-6.0.8)
* [Microsoft Edge WebView2 Runtime](https://go.microsoft.com/fwlink/p/?LinkId=2124703)
* [Visual C Runtimes All in One](https://www.techpowerup.com/download/visual-c-redistributable-runtime-package-all-in-one/)
* [DirectX](https://www.microsoft.com/en-gb/download/details.aspx?id=35)

# Tweaks / Customisation Tools to Try Out

You’ll notice that Windows doesn’t behave in the same way that SteamOS does, some of these tools will help you get closer to a similar experience.

### [Microsoft PowerToys](https://github.com/microsoft/PowerToys/releases/tag/v0.65.0)

I don't know how ANYONE uses Windows without this...

It also installs the following:

[.NET 6.0.8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/6.0#runtime-desktop-6.0.8)
* [Microsoft Edge WebView2 Runtime](https://go.microsoft.com/fwlink/p/?LinkId=2124703)
* [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist#visual-studio-2015-2017-2019-and-2022)

### [WinCornerX](https://www.maketecheasier.com/get-hot-corners-windows-10/)

If you miss the feature of hovering on the top left to bring up the activities menus. Simple set the top left corner to “All Windows”. I also recommend going into the advanced settings and changing the global time to something between 5 and 10.

### [Win Aero Tweaker](https://winaerotweaker.com/)

Too many customization tools to list! Also helps get rid of some of the Windows bloat and turn off some of the more annoying features.

### Some other tweaks

* [Search Deflector](https://github.com/spikespaz/search-deflector) - Search the web using the start-menu
* [Path Copy Copy](https://pathcopycopy.github.io/) - Lets you copy the current path in the context menu (right click) — I’m pretty sure I activated something similar in WinAeroTweaker.

## Zip tools

* [7Zip - imo the best archive tool](https://www.7-zip.org/)
* [Nanazip](https://github.com/M2Team/NanaZip) - a more modern-like fork of 7-zip.
  * Thanks to /u/[nightmareanatomy](https://reddit.com/r/WindowsOnDeck/comments/zxssoz/_/j22k4yn/?context=1) for bringing this one to my attention.

## Password Managers

Save yourself the trouble of having to type in login details to the game clients you have installed. Copy and paste them, or auto-fill them instead!

* [Bitwarden - password manager](https://bitwarden.com/)
* [1Password is also great](https://1password.com/)
* [KeepassXC](https://keepassxc.org/) - this application is free, but not as user friendly as the above two. 

## [Bleachbit](https://www.bleachbit.org/) - Keep your system clean

## [WSL 2.0](https://learn.microsoft.com/en-us/windows/wsl/install) - Linux on Windows

Install a Linux distribution on Windows so you can run Linux applications

* [Windows Subsystem for Linux](https://www.microsoft.com/store/productId/9P9TQF7MRM4R) - Microsoft Store
* [Guide on running Linux on Windows](https://learn.microsoft.com/en-us/cpp/porting/porting-from-unix-to-win32?view=msvc-170)

## Media Player

* [VLC Player - practically plays any media you throw at it](https://www.videolan.org/)
