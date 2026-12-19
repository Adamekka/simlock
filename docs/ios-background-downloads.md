# iOS background downloads

Ordinary slim leases disable `com.apple.mobileassetd` through the `other` category and `com.apple.amsengagementd` through `ios.slim.exclude`. This limits model and media downloads while leaving the shared background transfer service (`nsurlsessiond`) available to apps.

Add `--needs storekit` to a slim lease to enable the Apple Media Services dependency for purchase tests. Use `--mode full` when a test needs the full set of services. Both can generate background traffic.

Simlock creates and settles templates outside slim mode. The Fish updater applies `patches/simlock-ios-seeds.patch` to the Bun installation so both download services are disabled on temporary template devices. Their overrides stay separate from the settings applied to each lease.

After changing these settings or the installed patch, wait for leases and queued requests to clear, then run `simlock daemon restart`.

The overrides prevent new requests from these services. If an older template already queued transfers, `nsurlsessiond` can resume them when Simlock boots a copy.

## Known gaps

If another Mac still has the model-only patch on the same Simlock version, the Fish updater reports a patch conflict. It leaves local changes intact because it cannot assume they are safe to overwrite. After checking for local edits, reinstall a clean copy of Simlock and run the Fish updater again.
