Please try the fixes here before opening an issue. In general, try fixes from top to bottom

# Installing SDK Changing permissions of 'dsymutil': operation not permitted
- Run `wsl --shutdown` in a terminal and try again

# Install SDK stuck on Move Files
- This takes a really long time on Windows right now. Be patient, it may take several hours on slower systems.

# No devices found
- Ensure your device is connected via USB
- On Windows, ensure you have iTunes installed

# No error reporting, autocomplete, etc
- Check the SourceKit-LSP Tab in the bottom console for errors
- Restart SourceKit with Build > Restart LSP
- Build your app and then restart SourceKit with Build > Restart LSP

# App loads indefinitely
- Rerun with `--showMainWindow`. If the app works after this, please open an issue. If a blank screen is shown, please open an issue with the error from the console.

# Unable to login
- Try again (sometimes login randomly fails)
- Try a different anisette server in Edit > Preferences > Apple ID
- Reset Saved Credentials in Edit > Preferences > Apple ID

# Too many certificates
- Select a certificate to revoke in Edit > Preferences > Certificates
