# ViewCraft

ViewCraft is a Windows app for reaching your other computers:

- **Remote desktop between your own PCs.** Two PCs running ViewCraft connect to each other, on your home network by
  address or from anywhere by a 9-digit ID through a small server you run yourself (for example on Unraid). The screen
  goes over WebRTC, end-to-end encrypted, with clipboard, file transfer, monitor choice, sound and unattended access.
- **A VNC viewer** for any standard VNC server: Raspberry Pi (RealVNC, TigerVNC, wayvnc), Mac Screen Sharing, TightVNC,
  UltraVNC and others.

## Download

Get **ViewCraft-Setup-x.y.z.exe** from the [latest release](../../releases/latest) and run it. Windows 10 or 11, 64-bit.

Until the installer is code-signed, Windows SmartScreen may warn the first time: click **More info**, then
**Run anyway**.

Installed copies check this page for new versions, download them in the background and offer **Restart to update**.

## Get started

**At home (no server needed)**

1. On the PC you want to reach, turn on **Share this PC** at the top of ViewCraft's home screen. It shows its address.
   The first time, let Windows allow ViewCraft on **private** networks.
2. On the other PC, pick **ViewCraft PC**, type that address and press **Connect**.
3. Someone at the shared PC clicks **Allow**. Or set **Unattended access** with a password there, so you can connect
   when nobody is at it.

**From anywhere**

Run the ViewCraft server (one small Docker container, with an Unraid template in [`unraid/`](unraid/)) at home, then
give each PC its address once. Step by step:

1. [Server setup on Unraid](docs/Server-setup-on-Unraid.md)
2. [Access from outside your home](docs/Access-from-outside-your-home.md)
3. [Connecting your PCs](docs/Connecting-your-PCs.md)
4. [Troubleshooting](docs/Troubleshooting.md)

For other Docker hosts there's a compose file in [`server/`](server/). The server never sees your screen: it only introduces the two PCs and
relays encrypted traffic when they can't reach each other directly.

**VNC**

Pick **VNC server**, type the computer's name or address (for example `raspberrypi.local`) and press **Connect**.

## What's new

Each [release](../../releases) lists its changes.
