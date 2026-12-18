# Gnirehtet modernisation implementation plan

**Status** — Proposed. The [specification](spec.md) defines the release
requirements R1–R5. Paths below are relative to the repository root.
Checkboxes track implementation work. The investigation results below are
a baseline, not evidence that the new release passes.

## 1. Starting point and change order

Start at [Genymobile `1eb2e58`](https://github.com/Genymobile/gnirehtet/commit/1eb2e58bc91e268dba62561d11e3bebd9b100883),
the fork point on `master`. The only change since v2.5.1 updates README links.
Keep this history. Port reviewed changes in small commits with the original
authors, source revisions and applicable notices recorded.

| Reference | Reuse | Keep separate |
| --- | --- | --- |
| [dlukt v3.0.0](https://github.com/dlukt/gnirehtet/tree/v3.0.0) | Gradle migration, native packaging, Mio 1 event loop and real-socket tests | Its package name, signing setup, target SDK 29 and polling workaround |
| [DavidMANZI-093 v2.7.1](https://github.com/DavidMANZI-093/gnirehtet/tree/v2.7.1) | Deferred packet tests, framing fixes, monotonic timers and later dual-stack support | Its Makefile build, automatic notification grants and overlapping relay implementation |
| [Upstream PR #603](https://github.com/Genymobile/gnirehtet/pull/603) and [PR #610](https://github.com/Genymobile/gnirehtet/pull/610) | Android lifecycle changes and a controlled VPN discovery experiment | macOS controller, unconditional disconnect policy and unverified network workarounds |

Review the diffs against the fork point. Avoid merging both fork heads.
They change the same packet handling, client identity and release logic
in incompatible ways. Keep each step below independently testable.

1. Capture behaviour and fix failed startup in the existing relay.
2. Modernise the build and give the fork an independent identity.
3. Update the Rust relay under the captured tests.
4. Update Android lifecycle and connectivity detection, then raise the target SDK.
5. Integrate session recovery and test the complete path.
6. Package, verify and release the IPv4 build. Evaluate IPv6 separately.

## 2. Capture the baseline and fix startup first (R1, R3)

### 2.1 Reproduce the failure

The Linux review ran on x86-64 with Rust 1.97.0. Upstream passed 48 Rust
tests, 47 Java relay tests and two Android packet-stream JVM tests.
The JVM tests ran outside Gradle with Android stubs for the app tests.
A local UDP echo test passed with 12, 1,200 and 4,096-byte payloads. No APK
or phone was exercised. Re-run and save results for the implementation branch.

From the repository root on Linux, choose an unused port and run the following.

```sh
cd relay-rust
cargo test --locked
cargo build --release --locked
ADB=/usr/bin/false timeout 2s ./target/release/gnirehtet run -p 43487
echo "$?"
```

The current process logs the ADB error and stays alive until `timeout` returns
124. The fixed process should exit on its own with execution error 3. The
command uses a failing executable in place of ADB and never contacts a phone.

### 2.2 First change set

- [ ] Add a cross-platform fake ADB executable and process tests under
  `relay-rust/tests/`. Set `ADB` on each child process. Record arguments,
  script responses and bound test duration. Use ephemeral loopback ports
  and temporary directories. Exercise successful, failed and stalled commands.
- [ ] In `relay-rust/src/main.rs`, replace the detached `async_start` path
  for `cmd_run` with a supervised startup result. Keep `cmd_autorun` able
  to wait with zero clients. Preserve exit codes 1 for unknown command,
  2 for invalid arguments and 3 for execution failure.
- [ ] Split binding from polling in `src/lib.rs` and `src/relay/relay.rs`
  under `relay-rust/`. Hold the actual bound listener across startup.
  Start the selector before issuing the Android Start intent. Keep the
  selector and its `Rc<RefCell<_>>` objects on one thread. Send startup,
  shutdown and failure events across a channel and wake the poll loop.
  Propagate selector creation errors instead of unwrapping them.
- [ ] Route Ctrl+C through the same shutdown path as startup failure.
  Cancel outstanding ADB children, reap them, release the listener and
  undo only completed setup steps. Avoid exiting from the signal handler
  before cleanup finishes.
- [ ] In `cli_args.rs`, replace the port parse `unwrap()` with a usage
  error. Test non-numeric, zero and out-of-range ports. Reject invalid
  DNS and CIDR arguments before any device changes.

**Check** — An immediate ADB failure exits 3 before the test watchdog.
An occupied port invokes no ADB commands. A second process can bind the
port after failure. Standalone `relay` still accepts clients and `autorun`
survives one failed device. Test cancellation during startup as well as
after connection.

## 3. Build, identity and migration (R4, R5)

### 3.1 Separate the build upgrade from changes in Android behaviour

- [ ] Use [dlukt's build update](https://github.com/dlukt/gnirehtet/commit/32db7a82d07511873b72525f219adaf3ca8addb0)
  and its follow-up locks as the starting point. Reproduce its pinned
  combination of Gradle 9.9.4, Android Gradle Plugin 9.5.3, JDK 27,
  Android platform 37.2 and Build Tools 37.0.0 in a clean runner before
  adopting it. Keep the existing target 29 and minimum 21 for this step.
  Record the working versions and wrapper checksum in the repository.
- [ ] Update `build.gradle`, `settings.gradle`, `app/build.gradle`,
  `gradle/wrapper/` and `config/`. Replace JCenter with Google and Maven
  Central. Set the Android namespace, enable the BuildConfig used by
  `IPPacketOutputStream`, remove obsolete support test dependencies, update
  JUnit and run Android lint and Checkstyle. Use AndroidX for device tests.
- [ ] Retire `relay-java/` in a separate commit after preserving useful
  packet and CLI fixtures. Remove its settings entry, aggregate Gradle
  dependencies, scripts, JAR packaging and obsolete installation advice.
  Adjust the existing `release` script in the same change so it no longer
  calls removed tasks. Keep the Java sources under `app/`.
- [ ] Pin a Rust toolchain, commit `Cargo.lock` and use `--locked` in
  `relay-rust/build.gradle` and CI. Keep direct Cargo builds independent
  of the Android SDK. Verify `./gradlew :app:assembleDebug :app:testDebugUnitTest :app:lintDebug`
  and `cargo test --locked --manifest-path relay-rust/Cargo.toml`.

### 3.2 Make the APK and CLI agree

- [ ] Use `com.github.stoorps.gnirehtet` as the proposed application ID.
  Put the release version, Android version code, application ID and socket
  name in one checked-in properties file. Read it from Gradle and
  `relay-rust/build.rs`, with Cargo rebuild tracking. Generate or verify
  the Rust package version against the same source. Give debug builds a
  distinct identity and ensure the test CLI targets that identity.
- [ ] Update `AndroidManifest.xml`, the activity and service actions,
  `RelayTunnel.java`, the Rust install/query/start/stop commands and manual
  examples together. Use a fork-specific abstract socket on both sides.
  Keep the exported activity's permission check and the service's
  `BIND_VPN_SERVICE` protection. Verify the fully qualified component name
  against the built manifest, especially if the Java namespace differs.
- [ ] Locate the APK via `GNIREHTET_APK` first, then beside the resolved
  executable. Test paths containing spaces and invocation from another
  directory. If the installed client already matches, skip installation
  even when the archive's APK is unavailable.
- [ ] Replace indentation-sensitive `dumpsys package` parsing with a tested
  package query and explicit outcomes for absent, matching, older, newer
  and unrecognised versions. Fall back for older Android versions. Treat
  an ADB failure separately from absence. Surface signing conflicts and
  incompatible newer versions without automatic removal.

**Check** — Install beside v2.5.1, switch between the two distributions,
upgrade a previous fork build signed with the same key, and verify that
the fork's Stop and Uninstall commands leave the original app alone.
Compare the built APK's ID, version code and actions against CLI fixtures.

## 4. Modernise the Rust relay without changing IPv4 behaviour (R2, R5)

- [ ] Port the [Mio migration and socket tests](https://github.com/dlukt/gnirehtet/commit/570d5467bdc401a849703cc690f9d4f859c7fc6b)
  around the startup/shutdown changes from section 2. Establish the tests
  against the old implementation where possible. Preserve the four-byte
  client ID followed by raw IPv4 packets, the loopback-only listener,
  default port 31416 and `10.0.2.2` host alias.
- [ ] Update `selector.rs`, `tunnel_server.rs`, `client.rs` and TCP/UDP
  handling together. Drain readiness until `WouldBlock`, pause reads when
  output is full and resume on available capacity. Preserve queued data
  and TCP sequence accounting across partial writes. Review the
  [2.6.3 fixes](https://github.com/DavidMANZI-093/gnirehtet/releases/tag/v2.6.3)
  against the chosen model before porting them.
- [ ] Test partial and coalesced frames, invalid lengths, slow readers,
  UDP bursts, refused connects, TCP half-close, sequence wrap, reconnects
  and two clients transferring concurrently. Bound buffering and verify
  one stalled client cannot prevent another from progressing.
- [ ] Move cleanup deadlines to monotonic time. Update the Rust edition
  and dependencies in a separate change. Replace Chrono's old dependency
  chain and verify that [RUSTSEC-2020-0071](https://rustsec.org/advisories/RUSTSEC-2020-0071.html)
  for `time 0.1.45` no longer appears. Run `cargo audit` and review warnings
  and yanked versions. Do not copy either fork's lockfile wholesale.

**Check** — Run formatting, Clippy, locked tests and release builds on all
host OS families. Compare bidirectional TCP throughput, UDP delivery, CPU,
peak memory and reconnect time with v2.5.1 on the same hardware. Record
device, workload and repeated measurements. Investigate regressions before
changing the existing 16 KiB MTU shared by Android and Rust.

## 5. Android lifecycle and connectivity (R1–R4)

Work under `app/src/main/`. Make each target SDK change in its own commit
so device results can be compared with the previous target.

### 5.1 Own the VPN lifecycle

- [ ] Give `GnirehtetActivity` responsibility for requesting VPN consent
  and preserving the pending configuration across recreation. Handle
  cancellation explicitly. Give `GnirehtetService` sole ownership of the
  VPN descriptor, callbacks, forwarding workers and notification.
- [ ] Model stopped, connecting, connected, reconnecting and stopping
  states. Promote the service promptly with a connecting notification.
  Mark it connected only after `Builder.establish()` succeeds and
  `RelayTunnel` reads the full relay client ID. Ignore stale events from
  earlier attempts. Treat either forwarding worker exiting unexpectedly
  as a session failure so a one-way tunnel cannot appear healthy.
- [ ] Use one repeatable cleanup path for failed setup, Stop, `onRevoke`
  and `onDestroy`. Cancel retries, unregister callbacks, close the socket
  and descriptor, stop workers, remove the foreground notification and
  finish the service. Test blocking reads during shutdown. Stop on an
  inactive session must not start a foreground service.
- [ ] In `Notifier.java`, use an immutable Stop pending intent on supported
  APIs before increasing the target to 31. At API 33, request notification
  permission through Android and honour denial. Never run `pm grant` or
  change app operations to override a user's choice.
- [ ] Before targeting 34, declare and test the applicable foreground
  service type and permission. Check [Android's eligibility rules](https://developer.android.com/develop/background-work/services/fgs/service-types)
  for a configured VPN. Use `systemExempted` only where eligible. If
  `specialUse` applies, document the subtype in the manifest and test the
  first-consent flow. Validate target 36 as the first release candidate,
  then evaluate target 37 separately, including local network behaviour.
  Testing on Android 17 is required even if the target remains 36.

### 5.2 Test what apps see

The original `setAsUndernlyingNetwork()` scans once immediately after VPN
creation. The VPN may not yet be visible. [Issue #522](https://github.com/Genymobile/gnirehtet/issues/522)
describes a working browser alongside apps that report no internet.

- [ ] Build a small separate test app that records legacy
  `getActiveNetworkInfo()`, default network capabilities, DNS lookup and
  an uncached HTTPS request. Run it under an ordinary app UID. Collect
  `dumpsys connectivity` only as supporting evidence.
- [ ] Compare untouched platform behaviour, the original scan and the
  [PR #610 callback approach](https://github.com/Genymobile/gnirehtet/pull/610)
  on the same devices. Register before establishment, request VPN
  transport, remove the default `NET_CAPABILITY_NOT_VPN` filter and match
  the current interface in `onLinkPropertiesChanged`. Avoid blocking the
  service thread. Guard API 22 methods on API 21.
- [ ] Treat declaring the VPN as its own underlying network as an
  experiment. Check the return value, validation, routing and teardown.
  Enable the workaround only where the comparison shows a benefit without
  regressions. Otherwise keep platform defaults and document limitations.
- [ ] Repeat with Wi-Fi and mobile data off, then Wi-Fi on, after replug,
  with custom DNS, Private DNS and split routes. Check a fresh search or
  download in an affected app. Record which layer failed if the app still
  reports offline.

**Check** — Cover consent granted, cancelled and revoked, notification
permission denied, Stop before Start, repeated Stop, process recreation,
replacement by another VPN and interrupted transfers. No stale callbacks,
stuck notification or reconnect loop may survive deliberate shutdown.

## 6. Reconnect the right session (R1, R3, R4)

### 6.1 Supervise the selected device

- [ ] Extract ADB invocation and session supervision from `main.rs` into
  testable modules. Resolve a single authorised serial once for `run`.
  Pass that serial to subsequent commands, including cleanup. Keep a
  separate state entry per device for `autorun` and `autostart`.
- [ ] Give every ADB subprocess a deadline, capture bounded diagnostics
  and distinguish offline, unauthorised, absent and ambiguous devices.
  Start with proposed limits of 10 seconds for ordinary ADB calls, 120
  seconds for install and 60 seconds for consent and tunnel readiness.
  Use monotonic deadlines and test them with a controllable clock.
- [ ] Verify readiness against the selected app instance. Prototype a
  shell-readable `VpnService.dump()` status record with an attempt ID,
  state and relay client ID. Query it via the explicit service component
  and match the current attempt. Test availability on the oldest API and
  recent OEM builds before relying on it. Do not infer readiness from
  `am start` success or a different client's socket. If status cannot be
  read, report the unconfirmed state and time out with recovery guidance.
- [ ] Keep `start` usable with an independently running relay. Track which
  session created the reverse mapping. Check existing mappings before
  binding and recheck before removal. Never use `reverse --remove-all`.
  For a busy listener, explain the separate `relay` and `start` workflow
  instead of assuming the other process is compatible.

### 6.2 Recover from transport loss

- [ ] Update `adb_monitor.rs` to use the configured ADB executable for
  daemon recovery. Replace the fixed 1,024-byte device list with bounded
  reads of the length-prefixed ADB response. Handle EOF, daemon restart,
  split frames, long device lists and repeated events. Resynchronise the
  device list on reconnect. Keep the monitor and CLI on the same ADB server.
- [ ] When a previously connected device disappears, keep the listener
  and remember its serial, port, routes and DNS. On reauthorisation,
  restore the reverse mapping and let `RelayTunnelProvider` retry. Use
  bounded backoff. Do not launch another VPN for each monitor event.
  A live device with a stopped or revoked client must stay stopped.
  If the prior session cannot be confirmed, require an explicit restart.
- [ ] Keep retries cancellable. Stop suppresses pending reconnects before
  releasing resources. If a detached phone cannot be reached, report that
  local Stop is required. Redact serials, destination addresses and packet
  data from routine output, including ADB errors and connection logs.

**Check** — Extend the fake ADB tests with a second serial, daemon restart,
stale events, repeated reconnects and Stop during retry. On hardware, run
ten unplug/replug cycles, then restart ADB separately. Verify new traffic
and the original DNS and route choices after every recovery. Check that
another connected phone remains usable during the cable cycles. Verify
that explicit Stop while disconnected does not restart the VPN on replug.

## 7. Release verification and rollout (R1–R5)

### 7.1 Test matrix

| Run | Coverage | Record |
| --- | --- | --- |
| Every change | Linux, Windows and macOS Rust tests, fake ADB tests, loopback transfers, Android JVM tests, lint and debug APK build | Tool versions, failing commands and test reports |
| Android compatibility | API 21, 31, 33, 34, 36 and 37 on emulators or devices | Install, consent, start, transfer, stop, restart and API-specific outcomes |
| Physical USB | At least two vendors on recent Android, one phone without a SIM or with mobile data off, two connected devices | Section 5 connectivity results, section 6 recovery results and foreground behaviour with screen off |
| Release candidate | Linux x86-64 and ARM64, Windows x86-64, macOS x86-64 and ARM64 | Extracted archive, native execution, APK verification, upgrade and rollback |

- [ ] Add CI under `.github/workflows/`. Keep signing credentials out of
  pull-request jobs. Run dependency checks on lockfile changes and on a
  schedule. Pin build actions and tool versions. Run host tests on native
  runners where available and record manual checks for missing platforms.
- [ ] Build the release APK once from the tagged source, sign it using
  the fork's protected signing key and verify it with `apksigner verify
  --verbose --print-certs`. Check the manifest, version and certificate
  against the release metadata. Keep a recovery copy of the signing key
  outside the repository.
- [ ] Replace the current fixed Linux/Windows/Java packaging list in
  `release` with the target matrix above. Bundle the same signed APK,
  native relay, Windows launcher where needed, licence, applicable NOTICE
  contents and quick-start instructions. Verify the APK digest is identical
  across archives. Publish SHA-256 checksums and build provenance.
- [ ] Test extraction into a path containing spaces and launch from a
  different directory. Confirm the correct APK is used. Test a clean
  install and an in-place upgrade signed with the fork key. Document how
  to stop the fork and restart Genymobile's matching pair without forcing
  an APK downgrade.
- [ ] Update `README.md` and `DEVELOP.md` with the independent fork identity,
  supported versions, ADB prerequisites, timeouts, notification behaviour,
  default DNS (`8.8.8.8`), host loopback access, split routes and recovery
  instructions. Remove outdated Java relay and upstream download links.

**Release decision** — Attach the matrix results and known limitations to
the candidate. Hold publication for data loss, a stuck VPN, incorrect device
selection, unexpected traffic fallback or a signing mismatch. Restrict the
advertised platform list to verified builds. Retain the last working
artifacts and their checksums for rollback.

## 8. Follow-up milestones

- [ ] Add a read-only `doctor` command using the same ADB and session
  modules. Report the first failing layer and an actionable next step.
  Test that it makes no installs, grants or mapping changes.
- [ ] Evaluate an opt-in stop-after-disconnect policy with an explicit
  warning that Android may resume traffic over other networks.
- [ ] Port IPv6 separately using [PR #609](https://github.com/Genymobile/gnirehtet/pull/609)
  and the [v2.7.1 buffer regression](https://github.com/DavidMANZI-093/gnirehtet/releases/tag/v2.7.1).
  Keep IPv4 as the default. Cover address-family selection, routes, DNS,
  transport checksums, IPv4-only hosts and the full 65,575-byte ordinary
  IPv6 packet length. Verify multi-packet stream reads and sustained
  bidirectional traffic before advertising dual-stack support.
