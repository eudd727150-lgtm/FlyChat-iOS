# TeleDeck for iOS

Independent, **unofficial Telegram API client**, based on TelegramMessenger/Telegram-iOS. Not affiliated with or endorsed by Telegram. GPL-2.0-or-later for the covered application code; third-party components retain their respective licenses.

## Source releases

Complete corresponding source: https://github.com/eudd727150-lgtm/FlyChat-iOS/releases . Each **source-release asset** includes the modified main tree, checked-out dependency source, original license notices, build tools and a SHA-256 file manifest. The small GitHub repository is an index; use the attached full-source asset rather than its automatic Source code.zip.

Upstream base: `4334a025cfdfcbf10ed5d98d5f07914797e7c19f`. Modifications through 2026-12-20 are summarized in `NOTICE` and `docs/flychat-distribution.md`.

## Changes

- Selected blue-background dual-paper-plane TeleDeck branding and a prominent unofficial Telegram API disclosure.
- Up to 20 signed-in accounts, two local PIN/pattern credentials and account groups.
- Basic access without an active subscription: up to five chosen primary-group accounts; other accounts remain signed in but paused, secondary unlock disabled.
- Apple StoreKit subscription purchase, restore and verified entitlement handling.
- Square chat-list avatars and startup/settings fixes.
- A configurable 60-second automatic-lock grace interval and privacy cover while inactive.
- A chat-history ordering assertion fix preserving sponsored-message insertion and sorting.

Configured US subscription prices: USD 2/month or USD 20/year (not yet approved for sale); the purchase UI uses Apple's localized product prices. TeleDeck is separate from Telegram Premium. Official sponsored-message support is retained.

## Building your copy

1. Extract the full source archive. Dependencies are already included; no private repository access is required for their source. Check `SOURCE-MANIFEST.json` in the archive for per-file SHA-256 hashes, file modes, the source commit and all dependency revisions.
2. Install the Xcode version pinned by `versions.json` and its iOS platform support, and Python 3. The Make wrapper resolves the pinned Bazel version. Read the upstream `README.md` for the standard build workflow.
3. Copy `build-system/flychat-configuration.example.json` to a private file **outside this source tree**. Fill in your own Telegram API ID/hash, unique bundle ID, and Apple team ID. Keep credentials and signing material out of published repositories. Disable any capability your account cannot provision.
4. Generate the project using the supported wrapper:

   ```sh
   python3 build-system/Make/Make.py --cacheDir /tmp/flychat-bazel-cache generateProject --configurationPath /absolute/path/to/your-private-configuration.json --xcodeManagedCodesigning
   ```

5. Open `Telegram/Telegram.xcodeproj`, select the Telegram scheme, your own signing team and a compatible iPhone, then build. Distribution signing and App Store records require your own account configuration. See the upstream guide for Release builds.
6. `Telegram/FlyChatConfig.json` contains display preferences and public StoreKit product IDs, **not** paid entitlement flags. Replace product IDs with products registered for your own app. A self-built copy with no configured products operates in basic mode. You may modify GPL-covered source in accordance with its license.

These sources do not include a paid Apple membership, Telegram account, API credentials, live subscription products or signing keys. Local private paths, an existing app's numeric App Store ID and developer signing profiles are deliberately not distributed.

Support/privacy: https://eudd727150-lgtm.github.io/flychat-website/ . Contact: ydd727150@gmail.com.

## Current release preparation

App Store title: **TeleDeck: Unofficial Telegram**. Subtitle: **Multi-Account & Private Groups**. Chinese promotional text: 多账号切换，双密码分组，工作生活各有空间。

Build 10005 includes the Live Location purpose in the main app plist and uses system fonts in place of the two bundled Apple camera fonts. It also adds a visible Test Environment action on first launch for registered Telegram Test DC accounts. Test sign-in rejects personal numbers, disables contact sync at login, and keeps login tokens separate from production. Test servers may reject unregistered numbers or reset data. Telegram verifies sign-in and Apple verifies subscriptions. This build retains the app and framework privacy manifests. It also fixes the blank screen that could occur while an account profile was still loading and adjusts the welcome screen to fit the iPad window. Native TON wallet, transfer and staking functions are disabled for all users.

The release is configured for 145 storefronts. China mainland, the 27 European Union member states including France, Afghanistan and Morocco are excluded. App Store submission is still in preparation.

[TeleDeck 13.5 (10005) source and SHA-256 checksum](https://github.com/eudd727150-lgtm/FlyChat-iOS/releases/tag/teledeck-source-13.5-10005)

[Previous 13.5 (10003) source](https://github.com/eudd727150-lgtm/FlyChat-iOS/releases/tag/teledeck-source-13.5-10003)
