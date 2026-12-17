# Reference desk: MacBook, StarTech dock and Ubuntu Dell

I got tired of reaching behind two monitors to change inputs. My keyboard already had a switch for Bluetooth and 2.4 GHz, so I made both screens follow it. I used the cables, dock and receiver I already owned and spent **$0 on extra hardware**.

This is the original setup. Start with the
[general quick start](../README.md#quick-start) for a different pair of computers.

| Component | Reference hardware |
|---|---|
| Receiver host | Dell PC, Ubuntu 22.04.5, Python 3.10, ddcutil 1.2.2 |
| Bluetooth host | MacBook Pro M4 with a StarTech 116N-USBC-DOCK |
| Keyboard | Keychron K4 Ultra 8K with Ultra-Link 8K receiver (`3434:d028`) |
| Displays | Two HP E27 G5 monitors |

The original setup switched both ways. The current combined script has also been
tested using simulated hardware. The trackpad stays with the Mac and the
trackball with the Dell; Zaphodd does not route USB peripherals.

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

These monitors answer DDC/CI requests from the Dell **even while displaying the Mac**. Each HP gets its own direct connection to the Dell. The StarTech only handles the Mac side. This wiring uses DisplayLink Manager on macOS for the right display. No Mac software is needed for the automation itself.

## Inputs and configuration

| Keychron mode | Keyboard goes to | Left HP | Right HP |
|---|---|---|---|
| Bluetooth | MacBook Pro | HDMI | DisplayPort |
| 2.4 GHz | Dell | DisplayPort | HDMI |

[Reference INI](macbook-startech-dell.ini) records the four input values with
fictional EDID text serials. Replace both serials with the ones printed by
`ddcutil detect` before using the file. These monitors use HDMI-1 (`0x11`)
and DisplayPort-1 (`0x0f`); recheck the codes for a different cable or panel.

On this desk, post-switch verification took 11–12 seconds. This is an
observation from this setup, not a timing guarantee.
