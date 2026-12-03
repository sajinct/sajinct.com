# RustDesk for Windows 32-bit

Prepared 3 December 2026. This directory contains the **unmodified official
RustDesk 1.5.3 x86 Sciter legacy client**, renamed to apply your server settings.

## Install

1. Download the EXE in this directory to the 32-bit Windows computer.
2. Keep its complete filename, including the `host=`, `key=`, and `-install.exe` parts.
3. Run it and complete the standard RustDesk installation, including administrator approval.
4. Check the client's server settings and registration status before using it for remote support.

| Setting | Value |
| --- | --- |
| ID server | `rustdesk.inzoft.com` |
| Public key | `1tReBzyI0r45BmcCQf5XvZsGQldYOklYNjmtHUrI6tI=` |
| Relay | Automatic; the server advertises `rustdesk.inzoft.com:21117` |
| API server | Blank |

If an existing installation has an old explicit relay value, clear it or set it
to `rustdesk.inzoft.com:21117`. Existing MSI installations need a separately
planned migration before using an EXE installer. This package does not set a
permanent access password or initiate a remote-control session.

## Verification

- Windows PE machine type: `0x014c` (x86, 32-bit).
- Authenticode status at packaging: **Valid**.
- Publisher: **PURSLANE**.
- SHA-256 matches the official GitHub release asset digest:

```text
5f4a42c16d0326efee52a3bb84649f2d7d08352193266e94bdc10d6a0fd75dc0
```

The filename parser and installer suffix were reviewed in the corresponding
1.5.3 source. The original bytes and vendor signature are preserved. Renaming
the file after download to a short name removes the server-configuration mechanism.
Signing does not guarantee that SmartScreen will not display a reputation warning.

This is the legacy Sciter interface rather than the current 64-bit Flutter
interface. A complete installation, registration, and remote session on an actual
32-bit Windows computer remain to be tested; packaging checks do not establish
compatibility with every older Windows version.

## Source and licence

RustDesk is licensed under AGPL-3.0. This package does not modify or relicense it.

- [Official release](https://github.com/rustdesk/rustdesk/releases/tag/1.5.3)
- [Original official 32-bit executable](https://github.com/rustdesk/rustdesk/releases/download/1.5.3/rustdesk-1.5.3-x86-sciter.exe)
- [Corresponding source and build instructions](https://github.com/rustdesk/rustdesk/tree/1.5.3)
- [Licence](https://github.com/rustdesk/rustdesk/blob/1.5.3/LICENCE)
- [Filename configuration parser](https://github.com/rustdesk/rustdesk/blob/1.5.3/src/custom_server.rs)
- [Portable installer launch behavior](https://github.com/rustdesk/rustdesk/blob/1.5.3/libs/portable/src/main.rs)

The 64-bit download remains a separate file in the parent assets directory.
