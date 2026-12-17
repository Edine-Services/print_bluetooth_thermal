# Ting patches to print_bluetooth_thermal

Fork of [andresperezmelo/print_bluetooth_thermal](https://github.com/andresperezmelo/print_bluetooth_thermal), used by the Ting vendor app.

## Branches

- `main`: an unchanged mirror of upstream `main`. Never commit to it by hand.
- `ting` (default): upstream plus the patches below. The vendor app pins a commit on this branch in its `pubspec.yaml`.

## Patches

Base: upstream `8badc6a5`, the same code as pub.dev **1.2.5**. Every change is marked `Ting patch` in the code.

| File | Change | Why |
| --- | --- | --- |
| `android/src/main/kotlin/.../PrintBluetoothThermalPlugin.kt` | `handleWriteBytes` now writes on `Dispatchers.IO` and sends the result from the main thread. | Upstream wrote on Android's main thread. A printer that stops taking data (cover open, paper out) blocked the app and caused "app not responding". |
| `lib/print_bluetooth_thermal.dart` | `pairedBluetooths` splits `name#address` on the **last** `#`. | Upstream split on every `#`, so a printer with `#` in its name got the wrong address. |

iOS has no change. It writes with CoreBluetooth's asynchronous `writeValue`, which doesn't block. The vendor app also doesn't build for iOS.

Other write methods (`printstring`, `writebytesChinese`) still write on the main thread. The app doesn't call them.

## Upstream updates

`.github/workflows/sync-upstream.yml` runs every Monday (and on demand from the Actions tab):

1. It fast-forwards `main` to upstream `main`.
2. If `ting` doesn't have those commits yet, it opens a PR from `main` into `ting` and requests reviewers. The org currently blocks Actions from opening PRs, so until an admin allows that, it opens an issue with the new commits and a link to open the PR by hand.

Merge that PR with **Create a merge commit** (squash and rebase are turned off), so the patches above stay on top. If the PR shows conflicts, resolve them in the PR and keep both changes marked `Ting patch`.

The app doesn't change until someone moves the `ref` in the app's `pubspec.yaml` to the new `ting` commit and tests on a real printer.
