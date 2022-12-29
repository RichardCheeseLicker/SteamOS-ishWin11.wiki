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