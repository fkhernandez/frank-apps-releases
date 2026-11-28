# Tethercam iPhone 0.1.21 build 31

This iPhone build includes USB backpressure recovery, reconnect and encoder lifecycle fixes, and fewer capture restarts during source changes. The bundle identifier is `org.tethercam.app`.

`tethercam-source.zip` is the exact GPL-3.0 source snapshot for commit `a2f4e230f74f556e464c65df921f4dbe25102097`. The macOS workflow checks the archive hash, runs XCTest, and produces an ad-hoc-signed IPA for a sideloading app to re-sign.
