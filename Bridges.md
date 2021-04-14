### Overview

Currently, OnionFruit™ supports 3 types of bridges:

- Unobfuscated
- obfs4
- meek

### Setup
To configure a bridge server, open the settings window, navigate to the "Bridges" tab and enable the bridge option. You can then choose a bridge type and enter the bridge lines. If you are in mainland China and want to access Tor, try meek first (read the notes).

### Notes
- Bridges can be fetched from the [Tor BridgeDB](https://bridges.torproject.org/options)
- The only public meek server currently available is meek-azure. This can be used with the config line `meek 0.0.2.0:3 97700DFE9F483596DDA6264C4D7DF7641E1E39CE url=https://meek.azureedge.net/ front=ajax.aspnetcdn.com`
- Bridges will override any pre-existing setting relating to Tor input country (from the Tor config tab)