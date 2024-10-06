GNOME does not support tray indicators by default.
If you wish to enable the status icon, minimizing to the status icon or starting with SC Controller hidden, you will have to install additional packages and extensions:

 - `libayatana-appindicator` package, or if that is not available, the deprecated `libappindicator-gtk3` package
 - [gnome-shell-extension-appindicator](https://github.com/ubuntu/gnome-shell-extension-appindicator?tab=readme-ov-file#installation) to add support for the AppIndicator protocol in GNOME

Then add the following line at end of your `~/.profile` file and log out or restart your computer to apply the change:

```bash
export STATUS_BACKEND=AppIndicator
```
