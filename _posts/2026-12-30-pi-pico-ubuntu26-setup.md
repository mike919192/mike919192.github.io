---
layout: post
title:  "Raspberry Pi Pico Ubuntu 26.04 Getting Started"
---

# Background

This is an update to [Raspberry Pi Pico Ubuntu 24.04 Getting Started]({% post_url 2026-06-09-pi-pico-ubuntu-setup %}) with updated instructions for Ubuntu 26.04.

# Debugging

There are now three packages that need to be installed.

```
sudo apt install libhidapi-hidraw0 gdb-multiarch libftdi1-2
```

The instructions for setting up udev rules are the same, except for the restart command.

```
curl -O https://github.com/raspberrypi/openocd/blob/sdk-2.0.0/contrib/60-openocd.rules
sudo cp -pv 60-openocd.rules /etc/udev/rules.d
sudo udevadm control --reload-rules && sudo udevadm trigger
sudo systemctl restart systemd-udevd
```

# Stdio console over USB

The instructions for setting up UART are the same, except for the restart command.

```
sudo udevadm control --reload-rules && sudo udevadm trigger
sudo systemctl restart systemd-udevd
```

The instructions for setting up Putty are the same.
