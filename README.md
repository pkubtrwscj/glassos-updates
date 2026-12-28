# GlassOS updates

This public repo is the update channel for the GlassOS app.

- `update.txt` has the newest build number, name, APK URL and SHA-256.
- `GlassOS-latest-debug.apk` is the debug-signed APK for that build.

The private source repo `pkubtrwscj/glassos` publishes both files from its build workflow on every push to `main`. The app checks `update.txt`, downloads the APK when you tap **Get update**, checks the SHA-256, and opens Android's installer. You still tap Install.

This repo holds no source code and no personal data.
