# OnionFruit Connect Troubleshooting

Before contacting us, check out these common problems (and fixes).
> Please note we won't assist anybody running OnionFruit on Windows 7 or 8(.1)

### Proxy
If you need to connect through a proxy, we do not currently offer any method to connect. We may look at changing this in the future.

### Bridge
We currently support standard bridges (not obfsproxy or meek), which can be set in the settings dialog (right click on main window)

### Country Selection
If the country selection is only showing `Random`, please update to the latest version on the GitHub Releases. There was an issue with the Tor information service provider and as a result, are now using a different system.

### Crashes
If the app has crashed, it is likely we have been sent a report with all the info we need to fix it. If you wish to send us additional information, please email `inbox@dragonfruit.network` with the Subject `OnionFruit Crash Details` and let us know what you did and alongside any screenshots/evidence to speed up the patching process.

***

## Older Windows Bugs (7 and 8.1)
> If you are running OnionFruit on an unsupported platform, these are the only fixes we will give. If you have an error, search it online and have a look.

### `CLR20r3` Error
The CLR20r3 Error can be caused by Windows or .NET Framework. Some fixes include:

* Upgrade to Windows 10
* Reinstall .NET Framework
* Update .NET Framework to 4.7.2 or 4.8
