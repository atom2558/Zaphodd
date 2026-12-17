# Zaphodd

**One keyboard switch, two computers, two monitors.** Flip a Keychron K4 Ultra 8K to Bluetooth and both displays show the Mac. Flip it to 2.4 GHz and both show the Linux PC.

[Check your setup](#will-it-work-on-my-desk) · [Manual-only setup](#manual-only-setup) · [Try preview](#try-it-on-linux) · [Roadmap](#roadmap) · [Report hardware](https://github.com/tjspinks/Zaphodd/issues/new?template=hardware.md)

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

## Will it work on my desk?

The first things to test are the receiver and the monitor inputs. You can test them separately. Even if your keyboard is unsupported, the [manual-only setup](#manual-only-setup) can still switch compatible monitors.

| Component | Working reference | What matters for another setup |
|---|---|---|
| Keyboard | Keychron K4 Ultra 8K with Ultra-Link 8K | The current watcher expects USB ID `3434:d028`, matching HID descriptors and specific reply bytes. A matching brand alone is insufficient. |
| Receiver host | Dell running Ubuntu 22.04.5 | Linux with hidraw, I²C and ddcutil. The bundled background service uses systemd. |
| Bluetooth host | MacBook Pro M4 | This computer only needs keyboard pairing and video outputs. Other hosts are unverified. |
| Displays | Two HP E27 G5 monitors | Two unique text serials and HDMI-1 plus DisplayPort-1 per screen. Swap the codes per screen in [the example config](zaphodd.example.ini) to match your cables. |
| Video path | Dell direct, Mac via StarTech | The Linux side must reach both monitors over DDC/CI while the other input is active. Test this before relying on a dock or adapter. |

**Tried a different setup?** [Share a hardware report](https://github.com/tjspinks/Zaphodd/issues/new?template=hardware.md). A failed check helps narrow down support too. Omit serial numbers, network addresses and raw device dumps.

### Test coverage and limits

- The original setup switched both ways on Ubuntu 22.04.5 with Python 3.10, ddcutil 1.2.2 and the Keychron Ultra-Link 8K receiver `3434:d028`. The packaged version combines the original helper and watcher and has been tested with simulated hardware.
- Enable DDC/CI in both display menus. The current input codes are HDMI-1 (0x11) and DisplayPort-1 (0x0f).
- Keep a way to switch inputs manually. A radio disconnect can mean power loss, sleep or a different Bluetooth device. The Dell cannot confirm the Mac is awake or paired. Idle sleep and battery impact remain unverified.
- Already running the old watcher? See [upgrading](#upgrading-from-keychron-kvm) before starting another one.

## Manual-only setup

**Any keyboard works.** You can leave the receiver unplugged and skip the watcher. Run these steps on the Linux
computer connected to both displays. It must be able to read both monitors over
DDC/CI even when they show the other computer. Enable DDC/CI in each monitor menu.

Start in the [downloaded project](https://github.com/tjspinks/Zaphodd/archive/refs/heads/main.zip) directory. Review the script before running it with sudo.

1. Install Python 3 and `ddcutil`, load `i2c-dev` if needed, and run
   `sudo ddcutil detect`. Note each display's **text** serial.
2. Copy `zaphodd.example.ini` to `/etc/zaphodd.ini` if no configuration exists.
   Edit the two serials and the four input codes to match your cabling. The
   names `mac` and `dell` identify the two input sets, not required brands.
3. From the checkout, run `sudo python3 -I zaphodd.py status`. It should show
   both inputs. Try `dell` and `mac` one at a time, checking `status` after
   each. Try `left` or `right` for a split and `swap` to invert the layout.
   Skip all watcher and service installation steps.

If status cannot identify both monitors, wake them and check the serials,
cables and input settings before retrying. A missing monitor at discovery
prevents both writes. A display can still fail after a write starts. Use its
physical input menu if needed, then use `status` and a known working `mac` or
`dell` command to recover.

**Optional shortcut.** Install the script in a root-owned location.

```bash
sudo install -o root -g root -m 755 zaphodd.py /usr/local/sbin/zaphodd
```

Configure your desktop's shortcut to launch a terminal running
`sudo /usr/local/sbin/zaphodd swap` so it can ask for your password. Do not
make the script user-writable, add a passwordless sudo rule, or bind the
shortcut to an editable script in a home directory.

## Roadmap

Checked items are complete. The checklist lives in the README so you can track progress in your own fork. Each link opens the upstream issue with acceptance criteria.

**New here?** Start with [the setup guide](https://github.com/tjspinks/Zaphodd/issues/7). Fork the repo, create a branch and run `python3 -m unittest -v`. You can keep the change in your fork or open a PR linking the issue. Include your test results and redact hardware identifiers.

### P0 · Make a second desk easy to configure

- [ ] [#7 · Lead the README with a general setup guide and move the original desk to examples](https://github.com/tjspinks/Zaphodd/issues/7)
- [ ] [#4 · Add zaphodd discover and doctor for display and receiver checks](https://github.com/tjspinks/Zaphodd/issues/4)
- [ ] [#5 · Make host names and per-display input codes configurable](https://github.com/tjspinks/Zaphodd/issues/5)

### P1 · Support more layouts and separate the hardware interfaces

- [x] [#8 · Make manual switching usable with any keyboard](https://github.com/tjspinks/Zaphodd/issues/8)
- [ ] [#1 · Test sleep and wake without moving displays](https://github.com/tjspinks/Zaphodd/issues/1)
- [ ] [#6 · Handle rapid flips, slow DDC responses and configurable timing](https://github.com/tjspinks/Zaphodd/issues/6)
- [ ] [#9 · Separate switch triggers from monitor actions](https://github.com/tjspinks/Zaphodd/issues/9)
- [ ] [#10 · Isolate Linux DDC and platform-specific device access](https://github.com/tjspinks/Zaphodd/issues/10)
- [ ] [#3 · Support one or more monitors and named display layouts](https://github.com/tjspinks/Zaphodd/issues/3) — After #5.
- [ ] [#11 · Guide first-time setup with zaphodd init](https://github.com/tjspinks/Zaphodd/issues/11) — After #3, #4 and #5.

### P2 · Add devices, triggers and controller platforms

- [ ] [#2 · Support additional keyboard and receiver profiles](https://github.com/tjspinks/Zaphodd/issues/2) — Driver work follows #9. Hardware reports welcome now.
- [ ] [#14 · Add opt-in triggers for hotkeys, USB events and local automation](https://github.com/tjspinks/Zaphodd/issues/14) — After #9.
- [ ] [#12 · Add a native Windows controller](https://github.com/tjspinks/Zaphodd/issues/12) — After #9 and #10.
- [ ] [#13 · Add a native macOS controller](https://github.com/tjspinks/Zaphodd/issues/13) — After #9 and #10.

## Upgrading from Keychron KVM

The repo rename leaves your running installation unchanged. You can keep using it. To migrate, stop the old watcher with `sudo systemctl disable --now keychron-kvm.service` before previewing Zaphodd. Keep the old files for rollback. If you have `/etc/keychron-kvm.ini`, copy it to `/etc/zaphodd.ini` with `sudo cp -n /etc/keychron-kvm.ini /etc/zaphodd.ini` and check the mappings. The earlier two-script prototype stored serials in code, so start with the example configuration instead. Update any local shortcuts to the new executable after testing.

To roll back, stop and disable `zaphodd.service` before enabling the old watcher. Both versions share a watcher lock to prevent simultaneous polling.

## Try it on Linux

On the Linux receiver host, [download the project](https://github.com/tjspinks/Zaphodd/archive/refs/heads/main.zip) or clone it.

```bash
git clone https://github.com/tjspinks/Zaphodd.git
cd Zaphodd
```

Run the next commands from the project directory. Review the code first. It uses root for raw HID and I²C access. It requires no Python packages, network listener, SSH key or sudoers change.

```bash
sudo apt install python3 ddcutil
sudo modprobe i2c-dev
sudo ddcutil detect
sudo python3 -I zaphodd.py preview
```

Start on Bluetooth. Follow the prompts, then leave the keyboard idle long enough to sleep and wake it. Preview sends protocol queries and prints proposed actions without changing any monitor inputs. Press Ctrl+C to exit. If sleep triggers an unwanted switch, use manual mode only.

Copy the **text** serial from each display's EDID section into the matching side. Use the serial printed on the monitor to confirm left and right. Keep the actual config outside Git.

```bash
sudo test -e /etc/zaphodd.ini || sudo install -m 600 zaphodd.example.ini /etc/zaphodd.ini
sudoedit /etc/zaphodd.ini
sudo python3 -I zaphodd.py status
```

The first command preserves an existing config. With both screens showing the Mac, status should show left HDMI and right DisplayPort for the pictured layout. Check again from the Dell side. If that fails, check DDC/CI and try `sudo ddcutil --display 1 getvcp 60` for each display number. Some monitors ignore the inactive input.

## Install and test

```bash
sudo install -m 755 zaphodd.py /usr/local/sbin/zaphodd
sudo /usr/local/sbin/zaphodd dell
sudo /usr/local/sbin/zaphodd mac
```

Once manual switching and preview work, enable the watcher.

```bash
echo i2c-dev | sudo tee /etc/modules-load.d/zaphodd.conf
sudo install -m 644 zaphodd.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now zaphodd.service
sudo journalctl -fu zaphodd.service
```

Startup records the current radio state without moving the screens. Flip the switch after the baseline appears. Give the monitors time to settle between flips. On my desk, verification completed 11–12 seconds after each switch request. Ctrl+C exits the log view. The service keeps running.

### Manual controls

Run `sudo /usr/local/sbin/zaphodd MODE` on Linux. From a Mac with SSH access, use `ssh -t user@your-dell sudo /usr/local/sbin/zaphodd status` and replace the destination and mode.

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
sudo systemctl disable --now zaphodd.service
sudo /usr/local/sbin/zaphodd mac
sudo rm /etc/systemd/system/zaphodd.service /usr/local/sbin/zaphodd
sudo rm /etc/modules-load.d/zaphodd.conf
sudo systemctl daemon-reload
```
