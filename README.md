# USB audio volume fix for WirePlumber

Some USB audio devices report a decibel range that compresses most of the
desktop volume slider into a single hardware step. WirePlumber can ignore that
range using `api.alsa.ignore-dB` while retaining hardware volume control.

The supplied rule was tested on the Logitech Logi Dock, where playback was
nearly silent at 99% and suddenly very loud at 100%.

## Install for the Logi Dock

Requires PipeWire with WirePlumber 0.5. From this repository directory, pause
playback, then run:

```sh
install -Dm644 90-logi-dock-volume.conf \
  ~/.config/wireplumber/wireplumber.conf.d/90-logi-dock-volume.conf
systemctl --user restart wireplumber
```

The restart can reload a saved volume. Check the dock's output level and set it
low before resuming playback.

## What I observed

On Omarchy with PipeWire 1.6.12 and WirePlumber 0.5.19, ALSA reported 100
hardware steps spanning 0.00 to 0.39 dB for the Logi Dock (USB ID `046d:0af4`).
Before the rule, desktop levels of 5%, 10%, and 20% all selected hardware step
0. After the rule, they selected steps 5, 10, and 20. With the player's
per-stream volume back at unity, the dock was usable at 36%.

Run `amixer -c Dock sget PCM` to see the dock's hardware step. The rule matches
the Logi Dock card name so it can apply across units with different USB serial
numbers. The original test used an exact match for one unit.

## Adapt for another USB audio device

Run `wpctl status` to find the device ID under **Devices**, then run
`wpctl inspect <device-id>` and look for its `device.name`. Use that exact value
in the rule's `matches` block. While playback is paused, compare the raw mixer
steps at several low desktop volume settings with `amixer -c <card> contents`.
This rule is worth testing if the steps collapse to the same value and the
reported decibel range looks implausibly narrow.

## Remove

Delete `~/.config/wireplumber/wireplumber.conf.d/90-logi-dock-volume.conf` and
restart WirePlumber again.

[WirePlumber ALSA documentation](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/alsa.html) ·
[Report of the same symptom on other Linux distributions](https://www.reddit.com/r/linuxquestions/comments/1j39v6e/)
