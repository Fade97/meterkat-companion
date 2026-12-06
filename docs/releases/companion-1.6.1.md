# Meterkat companion 1.6.1

**No more console window on Windows:** about every 15 minutes a console window popped up, even over fullscreen games. It came from the Antigravity CLI's own auto-updater, which each poll run started in the background. Meterkat now turns that updater off for its poll runs (`AGY_CLI_DISABLE_AUTO_UPDATE=true`). Running `agy` yourself still updates it.
