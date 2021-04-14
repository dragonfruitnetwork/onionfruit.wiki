### Overview

Currently, OnionFruit™ supports 3 types of bridges:

- Unobfuscated (all versions)
- obfs4 (introduced in 2021.420)
- meek (introduced in 2021.420)

### Setup

1. Make sure the bridge you want to use is supported and you have the right version of OnionFruit™.
2. Open the settings page
3. Navigate to the "Bridges" tab
4. Enable the bridge option (toggle switch)
5. Select the bridge type and enter the bridge lines (as shown on the BridgeDB site or otherwise)

### Notes
- Bridges will override any pre-existing setting relating to Tor input country (from the Tor config tab)
- Bridges can be fetched from the [Tor BridgeDB](https://bridges.torproject.org/options)
- The only public meek server currently available is meek-azure. This can be used with the config line `meek 0.0.2.0:3 97700DFE9F483596DDA6264C4D7DF7641E1E39CE url=https://meek.azureedge.net/ front=ajax.aspnetcdn.com`