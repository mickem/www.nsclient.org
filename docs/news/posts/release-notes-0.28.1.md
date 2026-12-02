---
date:
  created: 2026-12-02
---

# 0.28.1 The Windows builds move to OpenSSL 3.5.10

0.28.1 is a small follow-up to 0.28.0 with one change: the Windows builds now
bundle OpenSSL 3.5.10 instead of 3.5.9. Nothing in the agent itself changed,
and nothing needs to be reconfigured.

The upstream release fixes thirteen issues, all rated Low, and none of them is
on a code path NSClient++ calls. The update is about the vulnerability scanners
that key on the DLL version: they flag every host still running 3.5.9 for all
thirteen, whatever the agent actually reaches.

## ✨ Highlights

- 🔒 **The Windows builds bundle OpenSSL 3.5.10.** `libssl-3-x64.dll` and
  `libcrypto-3-x64.dll` move from 3.5.9 to the 1 December 2026 upstream
  security release on the 3.5 LTS line, which clears the version-based scanner
  findings against 3.5.9 (#1824).
- 🛡️ **None of the fixes is reachable through NSClient++.** They are in QUIC,
  DANE, CMS / PKCS#7, AES-SIV / AES-GCM-SIV, the Suite B certificate flag and a
  `PEM_X509_INFO_read_bio_ex()` calling pattern the agent does not use. The
  security notice walks through each one.
- 🐧 **Linux and macOS are unaffected.** The DEB and RPM packages link the
  distribution's OpenSSL and get its fixes through ordinary OS updates; the
  macOS tarball carries the Homebrew `openssl@3` current at build time.

## 🔍 Detailed changes

### 🔒 Packaging — OpenSSL 3.5.10

Eleven of the thirteen fixes were published in November and are covered by the
OpenSSL 3.5.10 notice from 0.27.0, which found none of them reachable. The
release adds two, and NSClient++ reaches neither:

| CVE | Upstream issue | Why NSClient++ does not reach it |
|-----|----------------|----------------------------------|
| CVE-2026-84785 | A QUIC peer sending many small out-of-order `STREAM` fragments makes the receiver buffer reassembly nodes without bound | NSClient++ does not use QUIC; every listener and client speaks TLS over TCP. |
| CVE-2026-120666 | AES-SIV leaves AAD supplied after the plaintext out of the authentication tag | NSClient++ does not use AES-SIV. Its own encryption is AES-256-GCM (fleet bundles) and AES-256-ECB (Gearman). |

The same 1 December advisory also lists three Moderate issues
(CVE-2026-120665, CVE-2026-120667 and CVE-2026-123780). All three affect only
OpenSSL 4.0 and 4.1: upstream states that the 3.5 line is not affected, so
neither 3.5.9 nor 3.5.10 carries them. A scanner that reports them against the
bundled DLLs is matching on the advisory rather than on the affected versions.

The checksum recorded for the source tarball is the digest OpenSSL publishes
next to it, verified against a fresh download.

## ⚠️ Upgrade notes

The full list is on the [upgrading page](https://nsclient.org/docs/setup/upgrading/), and the security fixes are on the [security notices page](https://nsclient.org/docs/security/notices/).

- **Windows:** upgrade to clear the scanner findings against OpenSSL 3.5.9. No
  configuration change is needed. Nothing to do on Linux or macOS.

## Download

[You can download the new version from GitHub](https://github.com/mickem/nscp/releases/0.28.1){ .md-button }

// Michael Medin
