# PC Remote releases

Built versions of the **PC Remote** iPhone app and its Windows agent. The source code lives in a private repo.

## Get updates in KSign (one time)

1. Open **KSign** → **Sources** → **+**
2. Paste this link:

   ```
   https://raw.githubusercontent.com/DSMOnVR/pc-remote-releases/main/source.json
   ```

3. Install **PC Remote** from the source. New versions show up there as updates. Your settings and pairing are kept.

The same link works in AltStore, SideStore and Feather.

## Windows agent

The agent installed in `%LOCALAPPDATA%\PC Remote` checks `agent/version.json` every few hours and updates itself.
