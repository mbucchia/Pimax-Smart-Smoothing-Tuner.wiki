# Welcome to the Pimax-Smart-Smoothing-Tuner wiki!

This program provides means to tune the Smart Smoothing algorithm of Pitool or the Pimax Client for SteamVR applications.

In particular, this software allows the user to:
- Disable 1/3 rate (eg: force staying in 1/2 or disable smart smoothing when 1/2 is not possible);
- Push back on transitions to 1/3 rate (eg: stay longer in 1/2 before falling back to 1/3);
- Reduce spurious transitions in and out of 1/2 rate (eg: filter out frame time spikes).

DISCLAIMER: This software is not produced or endorsed by Pimax.

DISCLAIMER: This software is distributed as-is, without any warranties or conditions of any kind. Use at your own risks.

# Installing

**Latest download: [For Pimax Client 1.13](https://github.com/mbucchia/Pimax-Smart-Smoothing-Tuner/releases/download/1.13/Pimax-Smart-Smoothing-Tuner.zip)**

1) Download the `Pimax-Smart-Smoothing-Tuner.zip` file.
2) Make sure Pimax Client and SteamVR are not running.
3) Locate the `libpvrclient64.dll` file under `C:\Windows\System32` and rename it `reallibpvrclient64.dll`.
4) Extract the `libpvrclient64.dll` from the archive downloaded in step 1) into `C:\Windows\System32`.

To confirm that the tuner is properly installed, you may run SteamVR and inspect the log file `%LocalAppData%\Pimax-Tuner.log`.

# Removal

1) Make sure Pimax Client and SteamVR are not running.
2) Delete the `libpvrclient64.dll` file that you copied into the `C:\Windows\System32` folder during installation.
3) Locate the `reallibpvrclient64.dll` file under `C:\Windows\System32` and rename it `libpvrclient64.dll`.

Alternatively, you can re-install Pimax Client to clean everything up.

# Configuration

## Using presets (easy)

There are one or more `.reg` files in the ZIP file downloaded above (see [Installing](#installing)). Double-clicking the registry file will load all the settings for a specific preset. The available presets are:

| File name | Description |
| --- | --- |
| `Skip-1div3-Rate.reg` | Disable 1/3 rate (disable smart smoothing when 1/2 is not possible) |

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
