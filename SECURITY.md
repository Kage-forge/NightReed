# Security Policy

NightReed is a free, standalone Windows desktop application designed around local-first storage, strict privilege boundaries, and verifiable release artifacts.

## Privacy and Data Guarantees

1. **Local-First Storage:** Your feeds, articles, watchlists, settings, and downloaded files stay on your Windows PC. NightReed collects zero usage tracking, zero telemetry, zero analytics, and zero crash reports, and requires no vendor account. Optional self-hosted sync (Miniflux and FreshRSS) connects only when you configure it. Video previews open in your default browser rather than embedding third-party video players.
2. **Credential and Session Protection:** Saved site sessions and optional sync credentials are protected using native Windows current-user encryption rather than stored in plaintext, and decrypted values are cleared from memory after use. Member-only site sign-in runs inside a temporary, isolated browser window separated from normal app reading and blocked from accessing local app controls. Temporary sign-in profiles are wiped on capture, window close, lock activation, startup cleanup, and before installing updates.
3. **Fail-Closed Safety Defaults:**
   - **Offline Mode:** Offline Mode halts all outbound network traffic immediately, including private site sign-in. If local settings cannot be read or are damaged, NightReed fails closed and keeps outbound network traffic blocked by default.
   - **Master Passphrase Lock:** Optional Master Passphrase Lock immediately locks local views, blocks protected actions, background notifications, and remote media loads, and stays responsive during slow network operations. Clicking a Windows notification or launching a second app shortcut focuses the existing window without bypassing an active lock. Local reading storage is not full-database disk encryption in `v0.2.0`; users who need encryption at rest should enable OS-level full-disk encryption (such as Windows BitLocker).
   - **Network, Input, and Content Protections:** Outbound requests allow only standard `http` and `https` links, block private-network and loopback redirects by default, strip authentication headers on cross-origin redirects or protocol downgrades, and enforce strict size and nesting bounds against malformed or oversized feeds, articles, OPML files, and watchlist imports. Ingested feed and article HTML is sanitized to strip scripts, frames, forms, inline handlers, tracking pixels, and tracking parameters, while remote media loads pass through an authenticated local media proxy with content-type verification.
   - **Safe Download Handling:** Downloaded attachments neutralize risky Windows file types, reject symlink or junction escapes, commit files atomically, and mark downloaded files as originating from the web.
4. **Non-Destructive Local Operations:** Removing single posts, bulk read posts, folders, or watchlist items inside NightReed never deletes saved files in your user folders. Opening your downloads folder or highlighting a saved file strictly uses your persisted folder setting, rejects path traversal, relative paths, network shares, reserved Windows device names, and symlink escapes, and only highlights files in File Explorer without executing them. If NightReed opens a local database file created by a newer version of the app, it refuses safely without altering the file.

## Dependency and Build Hygiene

* **Dependency Audits:** Dependencies are audited before every release with zero known exploitable vulnerabilities targeting Windows.
* **Build Hygiene:** Release binaries (`nightreed.exe` and `NightReed_0.2.0_x64-setup.exe`) are checked before publishing to confirm local build paths and personal identifiers are redacted.
* **Signed Updates:** Built-in app updates use HTTPS-only downloads, are verified against signed release manifests before installation, enforce version-rollback protection, and fail closed while locked or in Offline Mode.

## Verifying Release Integrity (`v0.2.0`)

* **Release File:** `NightReed_0.2.0_x64-setup.exe` (`5.05 MB`)
* **SHA-256:** `D08D620461E658C867A0FF9418BB8BB2DC18A1EFACD4BE661DAB63659979903F`
* **Updater Signing Artifacts:** `NightReed_0.2.0_x64-setup.exe.sig` and `latest.json`

```powershell
Get-FileHash .\NightReed_0.2.0_x64-setup.exe -Algorithm SHA256
```

## Reporting a Vulnerability

1. Do not open a public issue with exploit details.
2. Use GitHub's **Private Vulnerability Reporting** tab (`Security` -> `Report a vulnerability`) to report issues privately.
