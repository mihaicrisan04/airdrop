# AirDrop CLI

Tested on macOS 26. The plist minimum of 13 is an API floor, not verified support.

## Preserve the share lifecycle

On Tahoe the picker can dismiss without transferring anything. Keep all four steps.

1. Activate as `.regular` and briefly foreground the app. `LSUIElement` or `.accessory` drops the session.
2. Run `NSApplication.run()`. `CFRunLoopRun()` misses AppKit completion callbacks.
3. Dispatch `service.perform(withItems:)` on the main queue from `applicationDidFinishLaunching` after activation.
4. Exit through `NSApp.terminate(nil)` to finish delegate callbacks.

Both local and Homebrew wrappers must `exec` the binary inside the ad-hoc signed `Airdrop.app` for `Bundle.main`. Homebrew puts it under `libexec`. No Developer ID or notarization.

## Local checks

With Xcode command line tools and `mise install`, run `mise run build` or `mise run test` (build and CLI smoke tests). `mise run install` replaces and re-registers `~/Applications/Airdrop.app` and writes `~/.local/bin/ad`.

Cover new flags and exit codes in `Tests/smoke.sh` against the built binary. Avoid source or plist assertions and mocked sharing. Exercise meaningful changes with a real consenting receiver. For regressions prefer separate reproducer and fix commits when authorized, with lowercase messages.

## Requested releases only

Group user-facing changes. Only commit, tag or push when explicitly requested. A direct request suffices for the named action.

1. `mise run bump 0.3.0` updates `Info.plist`. Match `ad --version` to the tag. Prepend a dated `## [0.3.0] YYYY-MM-DD` entry to `CHANGELOG.md`.
2. Commit as `v0.3.0`, tag `v0.3.0` and push with `git push origin main v0.3.0`. Check the release workflow for `Airdrop-v0.3.0.app.zip`. Retry via manual dispatch without retagging.
3. Run `mise run update-tap 0.3.0`. In `~/dev/personal/homebrew-tap` inspect `git diff Formula/airdrop.rb` before the tap commit (`airdrop v0.3.0`) and push.
