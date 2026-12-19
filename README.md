<p align="center"><img src="media/icon.png" width="120" alt="Rootstock icon: a tree with its roots showing"></p>
<h1 align="center">Rootstock</h1>
<p align="center"><b>Dual boot macOS on your gaming PC.</b><br>Free and open source. Coming soon.</p>
<p align="center"><img src="media/boot.gif" width="300" alt="Picking macOS in the boot menu, the desktop appearing, then the PC it's running on"></p>

> [!NOTE]
> Rootstock isn't out yet, so there's nothing to download here. To hear when it is, click **Watch > Custom > Releases** at the top of this page.

## What is it?

Rootstock is a tiny Linux system that does one job: run macOS full screen. You pick macOS when your PC turns on, and a little later you're at the Mac desktop. You never have to see Linux.

<table>
<tr>
<td><img src="media/boot-menu.jpg" alt="Boot menu listing CachyOS Linux, macOS and Windows"></td>
<td><img src="media/desktop.jpg" alt="The macOS desktop on a PC monitor"></td>
<td><img src="media/graphics-card.jpg" alt="The Radeon RX 6750 XT inside the PC"></td>
</tr>
<tr><td align="center">Pick macOS</td><td align="center">Use macOS</td><td align="center">On a PC</td></tr>
</table>

## Is it a virtual machine?

Yes. macOS runs in a virtual machine on a minimal Fedora system, with nothing else running next to it. Your graphics card does the drawing, through [reims-vgpu](https://github.com/steelbrain/reims-vgpu), which turns Apple's Metal graphics into Vulkan.

That's how it can use graphics cards macOS has no drivers for.

## What works

- Graphics acceleration
- Two monitors, up to 144 Hz
- Wi-Fi, Ethernet and sound
- iMessage, Final Cut Pro and Xcode
- iPhones and iPads over USB
- Bluetooth headphones, mice and keyboards, paired through the Rootstock app
- Hardware video decoding on AMD cards

## What doesn't

- AirDrop, Handoff, Sidecar and other features that need Apple's wireless hardware
- Apple Intelligence, and apps made only for Apple's own chips
- Netflix and possibly other protected video in Safari. Use Chrome instead, and if the picture is black, turn off graphics acceleration in Chrome's settings
- macOS versions after Tahoe, the last one for Intel Macs

## Tested hardware

| Graphics card | Geekbench 7 GPU (Metal) |
|---|---|
| Radeon RX 6750 XT | 92,054 |
| GeForce GTX 1660 Super | about 34,000 |

Both were tested in the same PC, with a Ryzen 5 5600G. Other hardware hasn't been tested yet.

**What you'll probably need:** 16 GB of memory (12 GB minimum) and an NVMe or good SATA SSD. This could change before release.

## Want to test it?

[Tell me what's in your PC](../../issues/new?template=hardware.yml). I'm picking a few testers with different hardware, so posting doesn't guarantee a spot.

## Before you ask

**When is it coming out?** When it's ready. There's no date yet.

**Will it erase Windows?** Rootstock is meant to go on its own drive, next to whatever you already have. Back up anything you care about first.

**Does it come with macOS?** No. It downloads macOS from Apple during setup.

**What's the license?** Rootstock's own code will be under the [MIT License](LICENSE). The projects it builds on, such as Fedora, QEMU and reims-vgpu, keep their own licenses.

**Is this allowed?** Apple's license only allows macOS on Apple hardware, so running it on a PC is outside that license. That's your call to make.

---

Rootstock isn't affiliated with or endorsed by Apple. macOS, Final Cut Pro, Xcode and iMessage are trademarks of Apple Inc.
