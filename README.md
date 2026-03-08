# Obsidian Desktop

Obsidian is a security-hardened fork of [Element Desktop](https://github.com/element-hq/element-desktop), a Matrix client for desktop platforms. This fork was built from a security audit of Element's cryptographic, real-time communication, and desktop application layers -- incorporating upstream patches, verifying their effectiveness, and applying additional hardening that Element does not ship by default.

## Motivation

Element is a capable Matrix client, but after auditing the codebase and its dependency chain I found that several critical vulnerability classes -- from E2EE protocol flaws to Electron misconfigurations -- required attention beyond what upstream provides out of the box. This fork pins patched dependency versions, validates that fixes are correctly applied, strips unnecessary telemetry surface area, and locks down the Electron runtime with security fuses and strict IPC controls.

## Security Work

### Olm/MegOlm Encryption

The Matrix E2EE stack has had significant protocol-level vulnerabilities. This fork audited the relevant matrix-js-sdk and matrix-react-sdk layers, pinned versions that include the fixes, and verified correct behaviour:

- **CVE-2022-39251** (High) -- MegOlm/Olm protocol confusion allowing trusted impersonation. The SDK accepted to-device messages encrypted with MegOlm instead of Olm, letting a malicious homeserver construct messages that appear to come from another user with no warning. Verified patched in the bundled SDK.
- **CVE-2022-39250** (High) -- Key/device identifier confusion in SAS verification. A malicious server admin could break emoji-based verification when cross-signing is used by injecting their own cross-signing identity. Verified patched in the bundled SDK.
- **CVE-2024-47080** (High, CVSS 7.7) -- The `sendSharedHistoryKeys` method unconditionally sent historical decryption keys to all of an invited user's devices regardless of verification status. A malicious homeserver could inject rogue devices to receive sensitive keys. Verified patched in the bundled SDK.
- **CVE-2023-28427** (High) -- Prototype pollution via specially crafted Matrix event strings, potentially disrupting data processing safety. Verified patched in the bundled SDK.

### WebRTC

Element Desktop inherits Chromium's WebRTC stack through Electron. This fork keeps Electron pinned to a current release to ensure upstream Chromium patches are present, and hardens the media authentication layer:

- **CVE-2023-7024** (Critical) -- Heap buffer overflow in Chrome's WebRTC, actively exploited in the wild. Mitigated by shipping Electron 40.x with current Chromium.
- **CVE-2022-2294** (High) -- Heap buffer overflow in WebRTC affecting Chrome/Chromium. Mitigated by shipping Electron 40.x with current Chromium.
- **CVE-2025-31126** (Medium) -- Element Call media key leakage where a malicious `element.json` well-known file could access media encryption keys used for calls. This fork does not ship an `element.json` well-known configuration and implements authenticated media request handling that restricts `Authorization` headers to the user's own homeserver.

### Desktop Application Hardening

Beyond incorporating upstream fixes, this fork applies Electron-level hardening that the default Element Desktop build does not enable:

- **CVE-2022-23597** (High) -- Remote code execution via vulnerable Electron version. Mitigated by current Electron and by enabling security fuses: `onlyLoadAppFromAsar`, `runAsNode: false`, `enableNodeOptionsEnvironmentVariable: false`, and `enableNodeCliInspectArguments: false`.
- **GHSA-963w-49j9-gxj6** (High) -- Access token exposure to third parties via malicious widgets. Verified patched in the bundled webapp; widget API surface reduced.
- **GHSA-w36j-v56h-q9pc** (High) -- Malicious homeserver events could prevent rendering of messages or entire rooms. Verified patched in the bundled webapp.

### Additional Hardening

- **Telemetry stripped** -- PostHog and Sentry analytics are disabled by default with empty/absent configuration, reducing data exposure and eliminating outbound telemetry traffic
- **Electron security fuses** -- Cookie encryption enabled, ASAR integrity validation enabled, file protocol privileges revoked, Node.js CLI flags blocked
- **Strict IPC allowlist** -- Renderer-to-main communication locked to a fixed set of named channels via the preload script
- **Conservative integrations** -- Third-party integration endpoints configured restrictively; no auto-loading of external widget managers
- **Content Security Policy** -- Restrictive CSP with `default-src 'none'` baseline, script sources limited to `self` and required external origins
- **Authenticated media** -- Media requests to `/_matrix/media/v3/*` are intercepted and upgraded to authenticated client endpoints with bearer tokens scoped to the user's homeserver only
- **Secure secret storage** -- Pickle keys and access tokens stored via Electron's `safeStorage` API backed by platform keychains (Keychain on macOS, Credential Manager on Windows, libsecret/kwallet on Linux)

## Usability Improvements

- Cleaner, distraction-free UI with streamlined branding
- Simplified welcome experience
- Dark-friendly color scheme with purple accent palette
- Reduced external service dependencies on the login screen
- Sensible defaults that match how most users actually configure the app

## Building

### Prerequisites
- Node.js >= 18
- pnpm

### Steps

```bash
pnpm install
pnpm run fetch --noverify --cfgdir ""
pnpm run build:ts
pnpm run build:res
npx electron .           # Run in dev mode
pnpm run build           # Build distributable
```

See the [upstream Element Desktop docs](https://github.com/element-hq/element-desktop) for detailed platform-specific build instructions.

## Copyright & License

This project is a fork of [Element Desktop](https://github.com/element-hq/element-desktop). See LICENSE files for details.
