# iOS background downloads

Ordinary slim leases disable `com.apple.mobileassetd` and `com.apple.amsengagementd`. This limits model and media downloads while leaving the shared background transfer service (`nsurlsessiond`) available to apps.

- `com.apple.mobileassetd` is off through the `other` category.
- `com.apple.amsengagementd` belongs to the `store` and `icloud` categories. `ios.slim.exclude` can't turn off a service in a category that stays on, so `ios.slim.except` leaves both categories out and `ios.slim.keep` lists every other service in them.

Simlock's lease hint and catalog show only category names, so they list `icloud` and `store` as off. The installed patch explains this in `simlock instructions`.

On iOS 18.5 or newer, full leases disable only `com.apple.mobileassetd`, which downloads Siri and other model assets. Every other service stays on. Simlock has no setting for this, so the installed patch adds it. Older iOS versions ignore these settings, so their leases are always full and can still download assets.

Add `--needs storekit` to a slim lease to enable the Apple Media Services dependency for purchase tests. Use `--mode full` when a test needs every service except asset downloads. Both can still download media.

For a test that needs downloaded assets, use `--mode slim --except other`. On iOS 18.5 or newer, it is the only lease that downloads them.

Simlock creates and settles templates outside slim mode. The installed patch also disables both download services on temporary template devices. Their overrides stay separate from the settings applied to each lease.

## Test copies made by Xcode

When a scheme has `parallelizable = "YES"`, `xcodebuild` runs the tests on a new copy of the leased simulator. It keeps the copy in `~/Library/Developer/XCTestDevices` and deletes it after the run. The settings above belong to one simulator, so the copy starts without them and downloads assets again. Simlock cannot see the copy, so it does not count toward the limit on running simulators.

Prevent the copy instead of changing its settings:

- In the scheme, set `parallelizable = "NO"` or leave the attribute out. Without it, Xcode uses "Swift Testing only", which still runs tests side by side inside the leased simulator. That is faster, but tests with short deadlines can time out on a busy Mac. Use `NO` for those.
- If the scheme still says `YES`, add `-parallel-testing-enabled NO` to every test command, `-xctestrun` runs included. This also makes Swift Testing run one test at a time. The installed patch adds this rule to `simlock instructions`.

Do not set `IDEMaxParallelTestingSimulators` to 1 for this. Passing it to `xcodebuild` in Xcode 27.3 crashed the test run.

## Maintenance

The Fish updater applies `patches/simlock-ios-seeds.patch` to the Bun installation.

Slim leases turn off every service in Simlock's categories unless `ios.slim.except` names its category or `ios.slim.keep` names the service. Simlock gives no warning when an update adds a category, or adds a service to `store`, `icloud` or `other`. After an update, compare both settings with `simslim profiles` and `simslim profiles <category>`, and remove services from `ios.slim.keep` that are no longer listed. The program is in Simlock's `dist/vendor/simslim` folder.

After changing these settings or the installed patch, wait for leases and queued requests to clear, then run `simlock daemon restart`.

The overrides prevent new requests from these services. If an older template already queued transfers, `nsurlsessiond` can resume them when Simlock boots a copy.

## Known gaps

A baseline saved from a `--mode slim --except other --needs storekit` lease no longer downloads assets when leased. Nothing is left to turn off in that lease, so Simlock saves the baseline as full. The combination is too unlikely to justify more patch code. Lease without the baseline when a test needs assets.

If another Mac still has an earlier version of the patch on the same Simlock version, the Fish updater reports a patch conflict. It leaves local changes intact because it cannot assume they are safe to overwrite. After checking for local edits, reinstall a clean copy of Simlock and run the Fish updater again.
