# FocusBridge — earn your breaks

**Focus. Move. Earn your breaks.** Focused computer work and optional Apple Health Move progress build a daily balance for selected distractions on your iPhone. When your balance runs low, eligible work or movement gives you a way to build it back.

**[Download FocusBridge on the App Store](https://apps.apple.com/app/id6837241978)** · [Try the latest TestFlight version](https://testflight.apple.com/join/JNZdkMqz)

Start with 35 daily minutes. Four eligible focused minutes on your computer earn one break minute. Optional Move milestones can add up to 40 minutes per account day. Only confirmed active use spends the balance; each access window lasts up to seven elapsed minutes. These are product rules, not measured average outcomes.

Start on your iPhone: choose **Continue without sign-in**, authorize Screen Time if you want protection, select your apps or websites, and tap **Done**. Sign in with Apple when you want account recovery and guided computer pairing. The app links you to the Mac or Windows installer and creates a private, one-use connection link. No Xcode or developer account is needed to install the App Store app.

The iPhone app is free, with no purchase, subscription or account-access expiry. TestFlight builds have Apple's individual build expiry. Mac, Windows and Android downloads are listed below; their platform-specific signing and test limits are documented.

See the [setup/support guide](SUPPORT.md) and [privacy notice](PRIVACY.md).
Support/privacy contact: [akshat.gosain1990@gmail.com](mailto:akshat.gosain1990@gmail.com).

Public installers and release notes only. Application source, server credentials, pairing links, device logs and developer archives do not belong in this repository. Do not use historical development-signed disk images as a public release.

## Mac Installation

Download the signed, Apple-notarized package from the [Mac companion release](https://github.com/akshat-gosain/FocusBridge-Downloads/releases/tag/macos-v0.3.4):

- `macOS-arm64.pkg`: Apple silicon (M-series Macs).
- `macOS-x86_64.pkg`: Intel Macs.

Install the iPhone app from the [App Store](https://apps.apple.com/app/id6837241978) or TestFlight, then sign in with Apple for computer pairing. Follow **Connect your computer → Mac** in the iPhone setup to install
the companion and connect both devices to that account. Mac installation alone
does not create an account.

Open the package and complete the standard macOS installer. It installs FocusBridge and the
official ActivityWatch collector into Applications. No Terminal commands or Xcode are needed.
Open FocusBridge, then use Connect your computer → Mac on the iPhone to send its private one-use link.
Confirm the connection on the Mac. Grant ActivityWatch Accessibility permission when requested,
choose productive apps, and optionally enable launch at login. Permissions remain your choice.

Add Safari as a productive app to earn from active web work when ActivityWatch can identify the page. YouTube, Instagram, and sites marked distracting are excluded.

macOS 14 or later is required. The iPhone app requires iOS 17.4 or later.

## Windows Installation

Download [FocusBridge for Windows x64](https://github.com/akshat-gosain/FocusBridge-Downloads/releases/tag/windows-v0.3.2).
The setup EXE includes the .NET runtime and official ActivityWatch collector; no
SDK, Terminal commands or separate collector installation is needed. Windows 10
version 2004 or later, or Windows 11, is required.

The Windows installer is currently **unsigned**. Windows may warn about or block
it. Its release page includes the signing status, SHA-256 and native check results.
Do not disable Windows security protections. A real-PC foreground/idle/browser
acceptance check is still outstanding.

The current iPhone app on the App Store and TestFlight includes installer links and Windows pairing.
Choose **Settings →
Connect your computer → Windows**, send the installer link to your PC, then create
a private connection link/code. Open FocusBridge on Windows and confirm Connect.

A Mac and a Windows PC can both contribute to one account. Productive seconds from
different computers are combined, with simultaneous intervals counted once, not
twice. Each computer needs its own one-use connection link. Adding Windows does
not disconnect a Mac or reset the phone balance. Use the ActivityWatch browser extension and enable **Count active browsing except excluded sites** for browser earning. See [Windows setup](WINDOWS_SETUP.md).

## Android Installation

[Download FocusBridge for Android](https://github.com/akshat-gosain/FocusBridge-Downloads/releases/tag/android-v0.3.1)
and follow the [Android setup guide](ANDROID_SETUP.md). The release-signed APK
requires Android 10 or later and includes guided account creation, permissions,
app selection and Mac/Windows pairing. One Android or iPhone spends an account's
balance; Mac and Windows can both contribute. No Android hardware was available
for physical acceptance; the release records that limit rather than claiming it
was tested on a phone. This APK is not a Google Play release.

## Third-Party Software

ActivityWatch is an independently developed, open-source application, not a hidden service.
Its original signature is preserved. See THIRD_PARTY_NOTICES.txt for upstream source and licensing.

## Support independent development

FocusBridge is currently free and independently funded. You can optionally [buy the developer a coffee](https://buymeacoffee.com/akshat_gosain_) to support development and hosting. Support does not purchase features, bonus minutes or a subscription. Installing the app creates no automatic charge or paid trial.
