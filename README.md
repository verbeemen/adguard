# Shared AdGuard rules

This repository keeps a single allowlist and blocklist for my nine-device
AdGuard lifetime subscription. The rules live in
[`adguard-rules.txt`](./adguard-rules.txt) and supplement AdGuard's built-in
filters.

Each device subscribes to the same custom filter. Changes published to the
repository can then be picked up when AdGuard updates its filters; they are not
synced instantly.

## Shared filter URL

```text
https://raw.githubusercontent.com/verbeemen/adguard/main/adguard-rules.txt
```

Commit and push `adguard-rules.txt` to the `main` branch before using this URL.
The URL must be accessible to each device without signing in; if the repository
is private, use a publicly accessible HTTPS host for the filter instead and
substitute that URL in the instructions below. Do not put credentials, license
keys, or sensitive domains in a public filter.

Use the raw text URL, not the GitHub page displaying the file. Add it as an
**ad-blocking custom filter**, not as a DNS filter: this list uses AdGuard
ad-blocking syntax.

## Install on each device

Install the appropriate AdGuard app and activate it with the account or
license associated with the subscription. Make sure a device slot is available.
Menu names can vary between app versions.

### Android

1. Install [AdGuard for Android](https://adguard.com/kb/adguard-for-android/installation/)
   from AdGuard's website and complete the setup, including the local VPN
   permission.
2. Open **Protection → Ad blocking**, then open the filters or filter editor.
3. Add a custom filter using the shared filter URL above, save it, and make
   sure it and AdGuard protection are enabled.

### macOS

1. Install [AdGuard for Mac](https://adguard.com/kb/adguard-for-mac/installation/)
   and complete its setup.
2. Open **Settings/Preferences → Filters**.
3. Click **+** in the filters list, add a custom filter from the shared URL,
   and enable its checkbox. Make sure AdGuard protection is on.

### iPhone

1. Install [AdGuard for iOS](https://adguard.com/kb/adguard-for-ios/installation/)
   from the App Store and complete its setup.
2. Enable AdGuard's Safari content blockers in iOS Settings, as prompted by
   the app.
3. In AdGuard, open **Protection → Safari protection → Filters → Custom**.
   Add a custom filter using the shared URL and enable it.

This installs the list for Safari protection, not system-wide DNS filtering.
Safari supports only a subset of AdGuard rule syntax, so test rules on iPhone
separately. See [AdGuard's Safari protection guide](https://adguard.com/kb/adguard-for-ios/features/safari-protection/).

### Linux

1. Install [AdGuard for Linux](https://adguard.com/kb/adguard-for-linux/installation/)
   (AdGuard CLI), then activate and configure it:

   ```sh
   adguard-cli activate
   adguard-cli configure
   ```

2. Install the shared filter and start protection:

   ```sh
   adguard-cli filters install https://raw.githubusercontent.com/verbeemen/adguard/main/adguard-rules.txt
   adguard-cli filters list
   adguard-cli start
   adguard-cli status
   ```

   If the filter is not enabled, use `adguard-cli filters enable` with the
   name or ID shown in the list. To check for filter updates, run
   `adguard-cli check-update`. See the [CLI settings guide](https://adguard.com/kb/adguard-for-linux/settings/)
   for proxy requirements and filter commands.

### Windows

1. Install [AdGuard for Windows](https://adguard.com/kb/adguard-for-windows/installation/)
   and complete its setup.
2. Open **Protection → Ad blocking → Filter editor**.
3. Add a custom filter from the shared URL, save it, and make sure it and
   AdGuard protection are enabled.

## Maintain and verify the list

1. Edit [`adguard-rules.txt`](./adguard-rules.txt), keeping one rule per line.
   Lines beginning with `!` are comments.
2. Commit and push the changes to `main`. Check that the raw URL above returns
   the updated text without authentication.
3. Wait for the next filter update or manually update filters in AdGuard. On
   each device, check that the custom filter is enabled and test the affected
   site or request.

Examples:

```text
! Block requests to this domain and its subdomains
||example.com^

! Allow matching requests to this domain and its subdomains
@@||example.com^
```

These are request rules: a basic blocking rule does not necessarily block
direct navigation to a page. An exception normally overrides matching blocking
rules, but not every possible filter or platform behavior. See the
[AdGuard rule syntax](https://adguard.com/kb/general/ad-filtering/create-own-filters/)
for details and compatibility.

**Current list:** review `app.fabric.microsoft.come` for a possible typo.
The block rule `||https://temptation.hln.be^` also combines a domain anchor
with a URL scheme; for a domain rule use `||temptation.hln.be^` instead if
that is the intended target. Verify changes before publishing.

If a rule does not work, confirm the URL is reachable and the filter has
updated, then check the rule syntax, AdGuard's filtering log where available,
and platform limitations. Some encrypted traffic or apps may require additional
configuration. Temporarily disabling the custom filter can help identify
whether it is responsible for a broken site.
