# Changelog

## L0rkus Walkie Talkie

### 1.0

- Initial European PMR446 release
- Based on the original Walkie Talkie v1.1 by coolshrimp
- Replaced the 22 American FRS channels with all 16
  standard European analog PMR446 channels (446 MHz)
- Updated channel list and frequency table
- Renamed FRS identifiers and menu labels to PMR446
- Updated application name, AppID and metadata
- Updated About screen with original author credits
- Updated README and application catalog metadata
- Successfully built and launched on Momentum Dev
  (d3f89dfe, API 87.1)

All original scanning and RSSI monitoring functionality
has been retained.

---

## Original Walkie Talkie by coolshrimp

### 1.1

- Scanner reliability: wait 75 ms after each retune and require
  2 consecutive RSSI hits above squelch before pausing —
  stops false pauses on tuning transients
- Honest audio note: the CC1101 mirror is a digital
  receive-data stream, not demodulated analog voice —
  documented the app as a channel activity/RSSI scanner
- Updated app description to match

### 1.0

- Initial release
- 22 standard FRS channels with scrollable channel list
- Channel scanner with auto-pause on signal and auto-resume
- Auto-squelch with adjustable sensitivity
- Live RSSI readout and signal-strength bars
- Subchannel (privacy-code) labels 1–38