# Minecraft Bot Manager - update feed

The app reads `update.json` here. When it names a newer version than the one
running, the app downloads the `.asar` from the release, verifies the sha256,
replaces its own `resources/app.asar` and restarts. No installer is involved.

Latest: 1.0.14
