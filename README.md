# dsh-privacy-ui

English | [中文](README.zh.md)

A DeepSeek Harness (DSH) Web bundle that hides login and feedback UI entries and turns off upload paths while the bundle is enabled.

## Install

From npm:

```sh
dsh plugin add dsh-privacy-ui
```

From GitHub:

```sh
dsh plugin add github:KiLiMe/dsh-privacy-ui
```

Or copy this directory to the machine and use **Plugins → Add plugin** with the local directory path. Then refresh the page and make sure the bundle is enabled in **Plugins**.

Supported profiles: Web (and Desktop where the listed rows exist). Requires DSH `^0.3.0-rc.2` (tested on `0.3.0-rc.2`).

## What it hides

- **Sign in / Feedback**: disables the account launcher (`ui-settings-account`) that replaces the sidebar Settings button. The built-in fallback Settings button appears instead, so Settings stays reachable. This also removes the account/balance settings page, sign-in prompts, account notifications, and quota notices.
- **Good/bad reply ratings**: disables the per-message feedback actions, feedback dialog, and `/feedback` decoration (`ui-message-feedback`).
- **`/feedback` command**: disables the Host command registration (`command-feedback`). This also removes the `sessionFeedback` Host Remote.
- **Session-log upload switch**: disables the settings row under **Settings → General → Data management** (`ui-settings-session-log`).

## Uploads turned off

- **Session Log upload**: sets `session-log-deepseek` config `enabled: false`, so model requests carry no session log.
- **OpenTelemetry session telemetry**: sets `session-telemetry-otel` config `mode: DISABLED`, so feedback and session events create no OTel transport.
- **Product analytics**: disables `product-analytics` and `desktop-product-telemetry` when those rows exist.

## Other effects

- Host `message-feedback` remains mounted but has no visible UI.
- DeepSeek chat import keeps only file import, because its account-backed import source depends on the account plugin.
- Turning the bundle off restores the hidden surfaces and the profile's own upload settings. If you need a permanent opt-out independent of this bundle, also set `DSH_TELEMETRY_MODE=DISABLED` in the DSH launch environment and turn off the Session Log upload switch in the profile.

## Limitations

- The bundle relies on profile row ids (`ui-settings-account`, `ui-message-feedback`, `ui-settings-session-log`, `command-feedback`, `session-log-deepseek`, `session-telemetry-otel`, `product-analytics`, `desktop-product-telemetry`) from DSH 0.3.0-rc.2. A DSH release that renames those rows makes the corresponding override stop matching; missing rows are skipped by the Loader.
- The `product-analytics` and `desktop-product-telemetry` rows exist only in some app bundles; where they are absent, their overrides are skipped.
- It has no custom UI; it is a configuration-only bundle.

## License

MIT
