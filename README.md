# ModernQQ

Replace QQ's official UI with a self-written Jetpack Compose interface — two skins (Material 3 Expressive and Miuix),
a full MaterialKolor/Monet theme engine, and a data bridge that talks to QQ's own NT kernel instead of re-implementing
the protocol.

- **Scope**: QQ — `com.tencent.mobileqq` (NT architecture)
- **Requires**: Android 8.0+ (minSdk 26), root + LSPosed 2.x with libxposed API 101/102
- **Framework API**: `io.github.libxposed:api` 102 (`XposedProvider` service entry, static scope)
- **Signature**: release APK signed with the project key; updates install over previous versions.
  Versions 0.1.0 and earlier were signed with a different key — uninstall them before installing 0.1.1 or later

## How it works

The module loads inside the QQ main process only (`:qzone`, `:msf`, `:qzone_plugin` are skipped, so nothing crash-loops
in subprocesses). On the host activity it mounts one full-screen `ComposeView` above the decor view **without clearing
the host content** — QQ's own fragments and view models keep working underneath, and a "native QQ" entry can hide the
overlay at any moment.

Nothing is reimplemented at the protocol level: chats, messages, contacts, avatars, group files and media come from QQ's
own services (`mqq.app.MobileQQ` → `IKernelService`, `IKernelRecentContactService`, `IKernelMsgService`, plus QRoute
where the kernel command is blocked by product permissions). Every bridge call is wrapped and falls back to a
null/false result instead of throwing, so a missing obfuscated name degrades one feature instead of crashing the host.

## Features

- Recent-chat list from the real NT kernel recent-contact service, with a three-tier fallback bridge
  (typed kernel call → signature scan of the service wrapper → null) so it survives obfuscation changes
- Chat detail: text/image/voice/sticker/ARK/red-packet rendering, send text, recall, forward, +1, chat records
- Contacts, user profiles, group members, new-friends requests, friend management
- Settings: UI mode (M3E / Miuix), theme mode, Monet seed, colour spec/style, navigation bar style, about page
- Login guard: UI is only mounted after QQ reports a logged-in account; before that it retries quietly
- Native fallback: a profile entry hides the overlay and shows stock QQ, with a floating "back to ModernQQ" button

## Known limitations

Group management actions, MarketFace/sticker sending, in-app voice recording, group files and wallet pages are still
being adapted to QQ's channel differences; they degrade to a "requires QQ host" hint rather than failing hard.

## Install

1. Install the APK from [Releases](https://github.com/Xposed-Modules-Repo/io.github.haperwu.modernqq/releases)
2. Enable **ModernQQ** in LSPosed and check **QQ** in its scope
3. Force-stop QQ, then launch it normally from the launcher (vendors that preload app processes can bypass Zygisk
   injection on a cold `am start`)

## Links

- Source, changelog, issues: https://github.com/HaperWu/ModernQQ
- UI design and implementation derive from [Material3 Tim](https://github.com/linx3141/Material3Tim) (@linx3141)
- License: GPL-3.0
