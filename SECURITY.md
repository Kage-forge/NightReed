# Security Policy and Verification (v0.1.1)

NightReed is a free, standalone Windows desktop application designed around local-first storage, strict privilege boundaries, and verifiable release artifacts.

## Core Security Guarantees

1. **Local-First Storage and Zero Tracking:** Your feeds, articles, settings, and downloaded files stay on your Windows PC. NightReed collects zero telemetry, zero analytics, and zero crash reports, and requires zero accounts. Optional self-hosted sync (Miniflux and FreshRSS) connects only when you configure it.
2. **Native Windows Credential Protection:** Saved site sessions and optional sync credentials are encrypted using native Windows current-user protection rather than stored in plaintext. Decrypted credentials are cleared from memory after use.
3. **Responsive Master Passphrase Lock:** Optional Master Passphrase Lock uses strong password-based key derivation and enforces a fail-closed in-app barrier. Locking clears visible reading state, blocks protected actions and media loads, and pauses background tasks. Background cloud syncs never hold the main application lock during network requests, so Master Passphrase Lock and window close stay immediately responsive even during slow or stalled syncs. Clicking a Windows notification or launching a second app shortcut focuses the existing window without bypassing an active lock.
4. **Honest Lock Scope:** Local feed and article storage is not full-database disk encryption in `v0.1.1`. Users who need encryption at rest for local reading data should enable OS-level full-disk encryption (such as Windows BitLocker).
5. **Isolated Temporary Sign-In Windows:** Member-only site sign-in runs inside a temporary, isolated browser window separated from the main reading view and app controls. Temporary sign-in profiles are wiped on capture, window close, lock activation, startup cleanup, and before installing updates.
6. **Fail-Closed Offline Mode and Network Safety:** Offline Mode halts all outbound network traffic immediately. If local settings cannot be read or are damaged, NightReed fails closed and keeps network traffic blocked by default. Outbound requests allow only standard `http` and `https` links, block private-network and loopback redirects by default, strip authentication headers on cross-origin redirects or protocol downgrades, and enforce strict size limits on feeds (up to `20 MB`), articles (`5 MB`), images and OPML imports (`10 MB`), and downloaded attachments (`100 MB`). Ingested feed and article HTML is sanitized to strip scripts, frames, forms, inline handlers, tracking pixels, and tracking parameters, while remote media loads pass through an authenticated local media proxy with content-type verification.
7. **Non-Destructive Cleanup and Safe Folder Access:** Deleting single posts, bulk read posts, or folders inside NightReed never deletes saved files in your downloads folder. Opening your downloads folder or highlighting a saved file strictly uses your persisted downloads folder setting, rejects path traversal, relative paths, network shares, reserved Windows device names, and symlink escapes, and only highlights files in File Explorer without executing them.
8. **Signed Updates and Rollback Protection:** Built-in updates use HTTPS-only downloads, cryptographic signature verification, and version-rollback protection. Update checks and installs fail closed while locked or in Offline Mode, and active temporary sign-in sessions are wiped before launching the Windows installer.

## Dependency Hygiene

Dependencies are audited before every release with zero known exploitable vulnerabilities targeting Windows.

## Verifying Release Integrity (v0.1.1)

* **Installer filename:** `NightReed_0.1.1_x64-setup.exe` (`4.86 MB`)
* **Expected SHA-256:** `315C5E6771F761AF0FFBF6A257101C090DFBB4B2BD1B0E2FFC8F70088BD5D610`
* **Updater signing artifacts:** `NightReed_0.1.1_x64-setup.exe.sig` and `latest.json`
* **Build path-redaction assurance:** Verified zero local machine paths or personal usernames embedded in `NightReed_0.1.1_x64-setup.exe` or standalone `nightreed.exe`

```powershell
Get-FileHash .\NightReed_0.1.1_x64-setup.exe -Algorithm SHA256
```

## Reporting a Vulnerability

1. Do not open a public issue with exploit details.
2. Use GitHub's **Private Vulnerability Reporting** tab (`Security` -> `Report a vulnerability`) to report issues privately.
