# Gnirehtet modernisation specification

**Status** — Proposed for the first independent release of [stoorps/gnirehtet](https://github.com/stoorps/gnirehtet). See the [implementation plan](plan.md) for sequencing, source references and tests.

## 1. Purpose

An Android device with Wi-Fi and mobile data switched off should be able to
use its computer's internet connection over USB. The user should be able to
plug in an authorised device, run `gnirehtet run`, approve Android's VPN prompt
on first use and get online. Unplugging and reconnecting the same device
should restore service without restarting the command.

Preserve the features that make Gnirehtet useful today. Neither end requires
root, the desktop command controls the session, and the phone needs no
configuration beyond USB debugging, ADB authorisation and VPN consent.

## 2. Scope and compatibility

| Area | First release |
| --- | --- |
| Android | Java VPN client. Retain Android 5.0 (API 21) as the proposed minimum and validate through Android 17 (API 37). |
| Desktop | Native Rust CLI and relay for Linux x86-64 and ARM64, Windows x86-64, and Intel and Apple silicon Macs. No desktop JVM required. |
| Networking | TCP and UDP over IPv4, full or selected routes, custom DNS and the existing host loopback alias. |
| Distribution | A directly downloadable archive per host platform, with a matching signed APK and verification instructions. ADB remains an external prerequisite. |
| Existing workflows | Keep the v2.5.1 commands, serial selection, DNS, route and port options, and the `ADB` and `GNIREHTET_APK` overrides. |

The fork has its own Android identity and signing key. It can be installed
alongside Genymobile's app. Only one VPN can be active for the same Android
user at a time. Switching distributions requires stopping the previous
session and granting the new app VPN consent. Users must be able to switch
back without removing the other distribution.

The compatibility promise covers the CLI and intended network behaviour.
Ship the relay and app as a tested pair. Detect an incompatible pair and
explain how to resolve it without silently downgrading or uninstalling an app.

## 3. User-visible requirements

### R1. Starting a session gives a definite result

- With one authorised device, `run` selects it and installs the matching
  client if necessary. With several devices, require a serial unless the
  user explicitly requests all devices.
- Distinguish waiting for permission, establishing the tunnel and connected.
  A connected tunnel alone does not prove internet or DNS availability.
- Report a failed operation and an actionable next step. A failed initial
  start must return a non-zero exit status within a documented deadline.
  A busy port must leave the device untouched.
- Preserve separate `relay` and `start` workflows. `autorun` can wait for
  future devices and continue serving others if one fails.

### R2. USB-only connectivity works in ordinary apps

- With other networks off, DNS, web browsing, uploads and downloads work
  through the host. Test apps that check Android's connectivity state before
  they send a request, as well as apps that try the network directly.
- Preserve the user's selected DNS servers and routes across reconnection.
  Document the default resolver, the behaviour of excluded routes and how
  the device can reach services on the host.
- Report known device or app restrictions accurately. The VPN cannot
  guarantee that an app requiring Wi-Fi or unmetered service will accept it.

### R3. Sessions recover and stop safely

- After a successful start, a cable interruption or ADB restart puts the
  session into a visible reconnecting state. Restore the same device and
  configuration when it returns. New connections should work again.
  Existing TCP connections may need to be reopened.
- During a temporary outage, keep the VPN in place by default so that a
  loss of USB does not silently move captured traffic to mobile data.
  Make the offline state and the way to stop explicit.
- Stop from the CLI, Ctrl+C, the Android notification or VPN settings must
  end the intended session. Repeated stops are harmless. A deliberate stop
  or revoked consent must not trigger an automatic restart.
- Clean up only resources owned by that session. If the phone is detached,
  explain how to stop the VPN locally. Never disrupt another device's session.

### R4. Users retain control of their device and data

Respect VPN and notification decisions. Denying notification permission
must not block tunnelling or prevent CLI Stop. Keep the host listener on
loopback. Document the trust placed in the authorised computer, the host
services reachable from Android and the effect of stopping the VPN.
Routine diagnostics should omit device serials, traffic destinations and
packet contents unless the user explicitly enables detailed logging.

### R5. Releases are maintainable and verifiable

A contributor can build and test from a clean checkout with documented,
pinned tools. Every supported archive contains the same verified APK, a
native relay, licence and attribution, and instructions for installation,
upgrade, troubleshooting and rollback. Publish checksums and identify the
APK signing certificate. The release process must distinguish this fork
from Genymobile's distribution.

## 4. Release acceptance

| Requirement | Evidence required before release |
| --- | --- |
| R1 | Automated tests cover failed startup, busy ports, missing or ambiguous devices, consent timeouts and successful independent relay operation. |
| R2 | USB-only device tests demonstrate DNS, HTTPS and bidirectional transfer, plus fresh results in an app that checks connectivity first. Custom DNS and split routes are verified separately. |
| R3 | Ten consecutive cable reconnects and an ADB restart restore new traffic without operator intervention. A second device stays connected during the first device's cable cycles. Explicit stop remains stopped. |
| R4 | Permission denial, VPN revocation, redacted logs, loopback binding and side-by-side installation are verified. |
| R5 | Each advertised platform passes an extracted-package smoke test. The signed APK, checksums, migration instructions and rollback procedure are verified against the release candidate. |

Record tested OS versions, device models and remaining limitations. If the
proposed minimum or a platform cannot be validated, revise the support
statement before advertising it.

## 5. Deferred work

Opt-in IPv6 is the next networking milestone after the IPv4 release. It must
work on a dual-stack host without breaking the default on IPv4-only hosts.
A diagnostic `doctor` command and an optional stop-on-disconnect policy can
follow once the session behaviour is stable.

A desktop GUI, Play Store distribution, a Kotlin rewrite, proxy support,
a new async runtime and continued distribution of the Java desktop relay
are outside this release. Keep the existing Java Android client.
