---
layout: post
title: Getting VNC between macOS and niri working
tags: macOS niri
---

I'd previously been relying on a janky `Xvnc` virtual display to get a VNC connection working to a computer that was running niri, but lacking a physical display. However, an alternative is to use [vkms](https://docs.kernel.org/gpu/vkms.html) to set up a virtual display -  allowing the use of [wayvnc](https://github.com/any1/wayvnc) and skipping the need for an X display.

## Setting and detecting the virtual display

First, make sure the `vkms` kernel model is enabled:

```bash
sudo modprobe vkms
```

This should create a virtual display that `niri` will be able to use as an output. We can verify that (connecting to an existing `niri` process via its socket):

```bash
systemctl --user show-environment | grep NIRI_SOCKET
# NIRI_SOCKET=/run/user/xxxx/niri.wayland-x.xxx.sock

export NIRI_SOCKET=/run/user/xxxx/niri.wayland-x.xxx.sock

niri msg outputs
# Output "Unknown Unknown Unknown" (Virtual-1)
#   Current mode: 1366x768 @ 59.790 Hz
#   [...]
```

## Running wayvnc

WayVNC only binds locally by default, so proxy `:5900` over SSH, and then connect to the Wayland display:

```bash
systemctl --user show-environment | grep WAYLAND_DISPLAY
# WAYLAND_DISPLAY=wayland-x

WAYLAND_DISPLAY=wayland-x wayvnc
```

## Configuring the display

It's possible to send messages to niri to request a different resolution / scaling factor be used. When picking a resolution, be sure refer to the "Available modes" listed for the virtual output in `niri msg outputs`.

```bash
# Set the resolution:
niri msg output Virtual-1 mode 1366x768

# Set the scaling factor
niri msg output Virtual-1 scale 1.25
```

## macOS annoyance #1

Apple include a VNC viewer as the "Screen Sharing" app, but this doesn't work well with `wayvnc`, asking for a VNC password even when the VNC server isn't configured to need one. I instead installed TigerVNC:

```bash
brew install tigervnc
```

## macOS annoyance #2

As of macOS 27.3 (Golden Gate), new "System & App Protection Override" controls seem to have messed up TigerVNC's ability to tap into the keyboard when operating in fullscreen mode. As of version 1.16-2, it [is designed to request OS permissions](https://github.com/TigerVNC/tigervnc/blob/1.16-branch/vncviewer/cocoa.mm#L47-L149), but this wasn't functional for me. To get a fully-functioning keyboard (including Super key mapping), I had to manually add the scaring-looking App Protection Override for TigerVNC app.
