# FocusBridge Support

Contact [akshat.gosain1990@gmail.com](mailto:akshat.gosain1990@gmail.com).
Include your app version, iOS/macOS version, approximate time/timezone and a short
description. Limited operational reports start after the in-app privacy notice;
optional detailed support logs can also be enabled in Settings when needed.
Do not send passwords, pairing links/codes, Apple credentials, push tokens or raw
Health records. Redact private details from screenshots.

## Release Status

The signed, Apple-notarized [Mac installers](https://github.com/akshat-gosain/FocusBridge-Downloads/releases/tag/macos-v0.3.2)
are available for Apple silicon and Intel. The public [TestFlight link](https://testflight.apple.com/join/JNZdkMqz)
is open to testers. App Store availability will follow its separate review and
release process. Mainland China is excluded from App Store availability
until its required local filings are available.

## Setup

If an older build rejects a nonempty selection during initial setup, update through
TestFlight to **0.3.0 (30)**. This fixes a status refresh overwriting the picker draft.
Choose your apps/categories/websites and tap **Done**. Existing accounts and balances
are preserved by the update; uninstalling is not required.

1. Install the iPhone app from the TestFlight link above,
   or from its App Store listing when released.
2. Sign up using Apple's native sign-in. Account access is free and requires no purchase.
3. Open the Mac installer link from the app on your own compatible Mac. Choose
   the package for Apple silicon or Intel. Windows PCs can use the
   [Windows companion](https://github.com/akshat-gosain/FocusBridge-Downloads/releases/tag/windows-v0.3.1).
4. Install the signed/notarized package containing FocusBridge and the official
   ActivityWatch app. Grant the permissions you choose through macOS itself.
5. Send the private one-use connection link from your iPhone to the Mac using
   AirDrop, or use the manual code fallback. The link expires in ten minutes.
6. Choose productive Mac apps. On iPhone, authorize Screen Time and select the
   apps/sites to protect. Apple Health is a separate optional connection.

## Balances And Protection

The day starts with 35 active distraction minutes. Each four productive Mac minutes
earns one additional minute. Optional Move-goal rewards add one minute per completed
5%, plus 20 minutes at 100%, up to 40 minutes/day. Only measured active use spends
your balance. Every access window relocks after at most seven elapsed minutes.

Protection additions apply immediately; removals take effect the next account day.
If usage monitoring is interrupted, the app relocks rather than inventing a charge
or leaving an unmetered window open. Retry protected access or contact support if
this repeats. iOS determines callback and Live Activity delivery; a display update
is not itself proof of measured usage.

Add Safari as a productive app on your Mac. Active Safari work earns when
ActivityWatch can identify the current page. YouTube, Instagram, and sites marked
distracting are excluded. On Windows, configure the ActivityWatch browser
extension and enable **Count active browsing except excluded sites**.
The Safari Shorts filter is separate from whole-site Screen Time protection and
requires enabling the extension and granting the site permission.

## Account And Health Data

Use Settings > Delete account in the iPhone app to request account deletion. You
may need to authenticate again with Apple. Contact support if deletion fails.
Disconnect Apple Health to stop further reads/uploads; previously earned rewards
remain. Manage the underlying Health records in Apple Health and ActivityWatch's
independent local data in ActivityWatch.

See [the privacy notice](PRIVACY.md) and [third-party notices](THIRD_PARTY_NOTICES.txt).
