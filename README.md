# Vena

Vena is a [Blood](https://blood-lang.org/) rewrite of [Spaceman](https://github.com/anomalyco/spaceman) for Apple silicon Macs. [Issue #1](https://github.com/odonckers/vena/issues/1) tracks the port.

## Try the preview

Use Blood 0.0.22 and Xcode Command Line Tools 16.3 or newer. With Blood on your PATH, run the following from the checkout.

```sh
blood pkg fetch
blood test
blood run
```

This build uses Blood's native `ui` and `ui.app` packages. By default, Vena checks for the running Spaceman app and reads Accessibility trust without requesting permission. The Spaceman warning takes priority even when access is granted. Relaunch Vena to refresh the status. The preview never enumerates or moves desktop windows.

Choose **Cycle focus**, **Grow**, then **Switch tab**. The second tile should keep focus and its 370-point width as Window 2 becomes Window 3. **Flip axis** starts an equal vertical split. **Shrink** reduces the focused tile by 50 points. **Reset** restores the original two columns. The sample display is fixed at 648 × 348 points.

## Inspect the focused app

Use the same signed app that received Accessibility access. This command keeps the current app in front, writes the count to a file and exits without opening the preview or requesting permission.

```sh
log=$(mktemp)
open -g -n -W --stdout "$log" build/Vena.app --args --inspect
cat "$log"
```

Pass only `--inspect`. Combining it with `--request-accessibility` opens the regular preview instead. The standalone `blood run vena.inspect.main` entry point runs the same probe under a separate executable identity.

The probe reads no titles and changes no permissions or frames. It counts standard, unminimized windows whose position and size are both writable. This is a preliminary filter. Passing it does not authorize arrangement.

The probe's exit code is separate from the exit code of `open`. Exit 0 reports a count, including zero. Exit 2 means the process lacks Accessibility access. Exit 3 means the focused app or its windows were unavailable.

## Build a local macOS app

```sh
blood check
blood lint
blood build
mkdir -p build/Vena.app/Contents/MacOS
cp Info.plist build/Vena.app/Contents/
cp vena build/Vena.app/Contents/MacOS/
codesign --force --sign "Apple Development" build/Vena.app
open build/Vena.app
```

Use the same Apple Development identity across rebuilds. If you have several, choose one from `security find-identity -v -p codesigning` and replace `"Apple Development"` with its certificate hash. For preview-only builds without a certificate, use `-` for ad hoc signing. Rebuilding an ad hoc app can invalidate its Accessibility grant even when the switch stays on. The lockfile pins the official Blood packages. Blood 0.0.22 has no formatter.

## Request Accessibility access

To ask macOS for access for the local app, launch it with the explicit flag.

```sh
open -n build/Vena.app --args --request-accessibility
```

Approve Vena in System Settings under Privacy & Security → Device Control and Data Access (Accessibility on earlier macOS versions), then relaunch it to refresh the status. The preview stays read-only even after approval.

## Implementation

- `layout.blood` owns the two logical slots, their current window bindings and split geometry. It rejects stale and duplicate replacement IDs. Identifying a real tab change from macOS events is still pending.
- `main.blood` handles the preview controls, renders planned sizes and displays the startup status. All window IDs are synthetic.
- `startup.blood` queries `NSRunningApplication` for the `anomaly.spaceman` bundle and checks Accessibility trust through Blood FFI. This snapshot does not detect standalone agents or other window managers.

## Replay two-window arrangement

The replay uses synthetic observations and never contacts the window server.

```sh
blood run vena.replay.main
blood run vena.replay.main -- refuse
blood run vena.replay.main -- conflict
```

The default run verifies both requested frames. In `refuse`, the second window stays put and the first returns to its original frame. In `conflict`, another manager appears after the first request. The replay stops with exit code 1 and issues no further requests, including rollback.

The transaction in `arrangement.blood` needs a fresh observation before each step. A future live adapter must check permissions and competing managers again each time. The preview's startup status alone cannot authorize a move.
