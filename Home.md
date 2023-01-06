# Welcome to the Pimax-Smart-Smoothing-Tuner wiki!

This program provides means to tune the Smart Smoothing algorithm of Pitool or the Pimax Client for SteamVR applications.

In particular, this software allows the user to:
- Disable 1/3 rate (eg: force staying in 1/2 or disable smart smoothing when 1/2 is not possible);
- Push back on transitions to 1/3 rate (eg: stay longer in 1/2 before falling back to 1/3);
- Reduce spurious transitions in and out of 1/2 rate (eg: filter out frame time spikes).

DISCLAIMER: This software is not produced or endorsed by Pimax.

DISCLAIMER: This software is distributed as-is, without any warranties or conditions of any kind. Use at your own risks.

# Installing

**Latest download: [2023-01-06](https://nightly.link/mbucchia/Pimax-Smart-Smoothing-Tuner/actions/artifacts/501114780.zip)**

1) Download the `Pimax-Smart-Smoothing-Tuner.zip` file.
2) Make sure SteamVR is not running.
3) Locate the `vrserver.exe` file in your Steam installation folder, typically under `%ProgramFiles(x86)%\Steam\steamapps\common\SteamVR\bin\win64` (you can copy/paste this whole string as-is in your explorer).
4) Extract the `libpvrclient64.dll` from the archive downloaded in step 1) into the folder identified in step 4). Do not be surprised if you are not overwriting an existing file: the goal is to _add_ our file to this folder, not replacing an existing file.

To confirm that the tuner is properly installed, you may run SteamVR and inspect the log file `%LocalAppData%\Pimax-Tuner.log`.

# Removal

1) Make sure SteamVR is not running.
2) Delete the `libpvrclient64.dll` file that you copied into the SteamVR folder during installation.

# Configuration

## Using presets (easy)

There are one or more `.reg` files in the ZIP file downloaded above (see [Installing](#installing)). Double-clicking the registry file will load all the settings for a specific preset. The available presets are:

| File name | Description |
| --- | --- |
| `Skip-1div3-Rate.reg` | Disable 1/3 rate (eg: force staying in 1/2 or disable smart smoothing when 1/2 is not possible) |

## Custom settings (expert)

NOTE: This is for advanced users only. You have been warned.

See [Custom settings (experts)](Custom-settings-(experts)).

# FAQ

**Q:** What applications/game does it work with?

It should do the job for any application going through SteamVR, whether it is using OpenVR or OpenXR for SteamVR.

It will not apply to Oculus mode and when using PimaxXR (they do not go through SteamVR).

# Join the discussions

Join the [OpenXR Toolkit's #pimax-technical](https://discord.gg/cTZ3pjuXpk) channel on Discord.

# Contributors

Special thanks to the following individuals for their contributions:

- DJSlane
