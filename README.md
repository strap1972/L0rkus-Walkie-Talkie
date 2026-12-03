# L0rkus Walkie Talkie — PMR446 Channel Scanner for Flipper Zero

A receive-only PMR446 channel scanner for the Flipper Zero, adapted from the original Walkie Talkie application by coolshrimp.

This European edition replaces the 22 American FRS channels with the 16 European PMR446 channels, using the Flipper Zero's built-in CC1101 radio.

> **Receive-only:** This application does not transmit.
>
> **Audio limitation:** The CC1101 provides a digital receive-data stream rather than demodulated analog voice. This application should primarily be used as a channel activity and RSSI scanner.
>
> Subchannel numbers are reference labels only. CTCSS/DCS decoding is not supported.

## ✨ Features

- All 16 European PMR446 channels (446 MHz)
- Scrollable channel list
- Automatic channel scanning in both directions
- Automatic pause when signal activity is detected
- Automatic scanning resume after signal activity ends
- Adjustable auto-squelch sensitivity
- Live RSSI readout
- 5-bar signal strength indicator
- 38 subchannel reference labels
- No external radio module required
- Receive-only operation

## 📡 PMR446 Frequencies

| Channel | Frequency (MHz) |
|---:|---:|
| 1 | 446.00625 |
| 2 | 446.01875 |
| 3 | 446.03125 |
| 4 | 446.04375 |
| 5 | 446.05625 |
| 6 | 446.06875 |
| 7 | 446.08125 |
| 8 | 446.09375 |
| 9 | 446.10625 |
| 10 | 446.11875 |
| 11 | 446.13125 |
| 12 | 446.14375 |
| 13 | 446.15625 |
| 14 | 446.16875 |
| 15 | 446.18125 |
| 16 | 446.19375 |

## 🎛️ Controls

### Listen Now

| Button | Short press | Long press |
|---|---|---|
| Up / Down | Change channel | Adjust squelch sensitivity |
| Left / Right | Change subchannel (0 = none) | Set scan direction |
| OK | Mute / unmute | Start, resume or stop scanning |
| Back | Open menu | Exit application |

### Menu / Channel List / Settings

| Button | Action |
|---|---|
| Up / Down | Move cursor |
| OK | Select or tune to channel |
| Left / Right | Toggle auto-squelch or adjust sensitivity |
| Back | Return to previous screen (long press exits the application) |

## 🔧 Building from Source

### Using Flipper FAP Studio

1. Clone this repository.
2. Open the project folder in Visual Studio Code.
3. Open the Flipper FAP Studio extension.
4. Select the application and appropriate firmware SDK.
5. Click **Build .fap** to compile.
6. Connect your Flipper Zero via USB.
7. Click **Build + Launch on Flipper** to install and run the application.

### Using uFBT

The application can also be compiled using [uFBT](https://github.com/flipperdevices/flipperzero-ufbt) from the project directory:

```sh
ufbt
```

To build, install and launch the application on a connected Flipper Zero:

```sh
ufbt launch
```

### Tested Environment

| Component | Version |
|---|---|
| Device | Flipper Zero |
| Firmware | Momentum Dev |
| Firmware build | d3f89dfe |
| uFBT | 0.2.6 |
| IDE | Visual Studio Code |
| Build frontend | Flipper FAP Studio |

Compatibility with other firmware versions has not yet been verified.

## 📦 Installation

Copy the compiled `l0rkus_walkie_talkie.fap` file to the following directory on your Flipper Zero SD card:

`apps/Sub-GHz/`

Launch the application from the Sub-GHz applications menu.

## ⚖️ Legal Notice

This application is receive-only and does not transmit. Users are responsible for complying with local radio reception and privacy regulations.

## 👤 Credits

- **coolshrimp (Coolshrimp Modz)** — Original application and development.
- **strap1972** — European PMR446 adaptation.

Original project:
https://github.com/coolshrimp/flipperzero-walkie-talkie

## 📄 License

This project is licensed under the MIT License.

Original copyright (c) 2026 Coolshrimp Modz.

See the [LICENSE](LICENSE) file for details.