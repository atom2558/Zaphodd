# Keychron KVM

**Flip the switch on a Keychron K4 Ultra 8K and both monitors follow the keyboard.**

I wanted to stop reaching behind two monitors every time I swapped computers. The keyboard already had a switch for Bluetooth and 2.4 GHz. All I needed was a way for the screens to notice.

A small Python service on my Ubuntu Dell listens to the Keychron receiver and changes the inputs on both HP displays over their existing cables. The Mac stays on a single USB-C dock cable. I spent **$0 on extra hardware**.

| Keychron mode | Keyboard goes to | Left HP | Right HP |
|---|---|---|---|
| Bluetooth | MacBook Pro | HDMI | DisplayPort |
| 2.4 GHz | Dell | DisplayPort | HDMI |

The trackpad stays with the Mac and the trackball stays with the Dell. This project switches video and follows the keyboard. It doesn't route USB peripherals or share a clipboard.

## Wiring

```mermaid
flowchart TB
    K["Keychron K4 Ultra 8K"]
    M["MacBook Pro M4"]
    D["Dell · Ubuntu 22.04"]
    S["StarTech 116N-USBC-DOCK"]
    L["Left HP E27 G5"]
    R["Right HP E27 G5"]
    K -.->|Bluetooth| M
    K -.->|2.4 GHz receiver| D
    M ==>|USB-C + charging| S
    S -->|HDMI 3 · native| L
    S -->|DisplayPort · DisplayLink| R
    D -->|Direct DisplayPort + DDC/CI| L
    D -->|Direct HDMI + DDC/CI| R
    style M fill:#174593,color:#fff
    style S fill:#174593,color:#fff
    style D fill:#116047,color:#fff
    style K fill:#6d3399,color:#fff
```

The trick is that these monitors answer DDC/CI requests from the Dell **even while displaying the Mac**. Each HP gets its own direct connection to the Dell. The StarTech only handles the Mac side. This wiring uses DisplayLink Manager on macOS for the right display. No Mac software is needed for the automation itself.

## Before you install

- The original setup switched both ways on Ubuntu 22.04.5 with Python 3.10, ddcutil 1.2.2 and the Keychron Ultra-Link 8K receiver `3434:d028`. The packaged version combines the original helper and watcher and has been tested with simulated hardware.
- Both monitors need DDC/CI enabled, unique text serials, HDMI-1 and DisplayPort-1. Other receivers, firmware and input codes may need code changes.
- Keep a way to switch inputs manually. A radio disconnect can mean power loss, sleep or a different Bluetooth device. The Dell cannot confirm the Mac is awake or paired. Idle sleep and battery impact remain unverified.
- This is a standalone installation. If you already run the original two-script prototype, keep that working setup or back up its executable and systemd unit before replacing them. Never run both watchers together.

## Try it on Linux

Run these commands from the project directory on the receiver host. Review the code first. It uses root for raw HID and I²C access. It requires no Python packages, network listener, SSH key or sudoers change.

```bash
sudo apt install python3 ddcutil
sudo modprobe i2c-dev
sudo ddcutil detect
sudo python3 -I keychron_kvm.py preview
```

Start on Bluetooth. Follow the prompts, then leave the keyboard idle long enough to sleep and wake it. Preview sends protocol queries and prints proposed actions without changing any monitor inputs. Press Ctrl+C to exit. If sleep triggers an unwanted switch, use manual mode only.

Copy the **text** serial from each display's EDID section into the matching side. Use the serial printed on the monitor to confirm left and right. Keep the actual config outside Git.

```bash
sudo install -m 600 keychron-kvm.example.ini /etc/keychron-kvm.ini
sudoedit /etc/keychron-kvm.ini
sudo python3 -I keychron_kvm.py status
```

The first command replaces any existing config. Skip it if you already have one. With both screens showing the Mac, status should show left HDMI and right DisplayPort for the pictured layout. Check again from the Dell side. If that fails, check DDC/CI and try `sudo ddcutil --display 1 getvcp 60` for each display number. Some monitors ignore the inactive input.

## Install and test

```bash
sudo install -m 755 keychron_kvm.py /usr/local/sbin/keychron-kvm
sudo /usr/local/sbin/keychron-kvm dell
sudo /usr/local/sbin/keychron-kvm mac
```

Once manual switching and preview work, enable the watcher.

```bash
echo i2c-dev | sudo tee /etc/modules-load.d/keychron-kvm.conf
sudo install -m 644 keychron-kvm.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now keychron-kvm.service
sudo journalctl -fu keychron-kvm.service
```

Startup records the current radio state without moving the screens. Flip the switch after the baseline appears. Give the monitors time to settle between flips. On my desk, verification completed 11–12 seconds after each switch request. Ctrl+C exits the log view. The service keeps running.

### Manual controls

Run `sudo /usr/local/sbin/keychron-kvm MODE` on Linux. From a Mac with SSH access, use `ssh -t user@your-dell sudo /usr/local/sbin/keychron-kvm status` and replace the destination and mode.

| Mode | Effect |
|---|---|
| `status` | Read both inputs |
| `mac` / `dell` | Put both screens on one computer |
| `left` / `right` | Show the Dell on that side and the Mac on the other |
| `swap` | Invert both screens |
| `preview` | Watch radio state without switching, the default |
| `run` | Run the live watcher in the foreground |

The watcher preserves split layouts. Use `mac` or `dell` to leave split mode. Stop the service before previewing again. Restart it after editing the config.

## How it works

1. Find the receiver by USB ID and HID descriptor signatures, independent of device numbering. Open the two vendor interfaces only. The program never reads the keyboard's typing interface.
2. Send the VIA protocol version query on usage page `0xFF60` about once per second. Two consecutive replies beginning `01 00 0c` after an offline baseline select the Dell.
3. Three missed replies plus a matching `b6 e2 01 00` disconnect report on `0xFFC1` near the loss select the Mac. Silence alone never requests the Mac. After a sustained outage, renewed replies can select the Dell.
4. Identify displays by EDID serial, read both inputs and check for a split under one lock. Set VCP feature `0x60` only on displays that need to change. Wait four seconds and retry reads if a monitor returns a DDC NULL message. A partial switch can leave a split. Use a manual command to recover.

Protocol references include the [Linux hidraw API](https://docs.kernel.org/hid/hidraw.html), [community notes on the Ultra launcher protocol](https://github.com/mukaschultze/keychron-v5-ultra-openrgb/blob/master/protocol.md) and [ddcutil setvcp](https://www.ddcutil.com/command_setvcp/). The packet signatures here come from my receiver. This is an independent hobby project.

## Tests and removal

Run `python3 -m unittest -v` without sudo. The tests simulate HID reports and display responses, including transient read failures. To stop automatic switching and return to the Mac, run the first two commands below. The remaining commands uninstall this version and leave your config in place.

```bash
sudo systemctl disable --now keychron-kvm.service
sudo /usr/local/sbin/keychron-kvm mac
sudo rm /etc/systemd/system/keychron-kvm.service /usr/local/sbin/keychron-kvm
sudo rm /etc/modules-load.d/keychron-kvm.conf
sudo systemctl daemon-reload
```
