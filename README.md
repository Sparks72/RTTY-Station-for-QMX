# RTTY Station for QMX

A complete RTTY (Baudot, 45.45 baud and up) transmit/receive station that runs in your web browser, made for the **QRP Labs QMX / QMX+** and also working with the **Yaesu FT-710** and **Icom IC-7300**.

One self-contained HTML file. Nothing to install: open it in Chrome or Edge, plug the radio in by USB, and you're on the air.

> An independent program by Paul, G4ADF / DJ0CU. It is not made by or affiliated with QRP Labs, Yaesu or Icom.

![RTTY Station for QMX](screenshot1.jpg)

**Run it online:** https://sparks72.github.io/RTTY-Station-for-QMX/
(or download `index.html` and double-click it to run offline)

---

## Features

**Receive**
- Waterfall and spectrum with click-to-tune, hover frequency readout and mark/space markers
- **I/Q mode (QMX):** a 48 kHz wide waterfall labelled in real RF kHz, covering a whole RTTY segment at once (zoom 48 / 24 / 12 / 6 / 3 kHz)
- Three decoders running side by side (Normal, Flutter, Plain, Narrow) and a **best guess** window that follows whichever decoder is copying best
- **Skimmer:** decodes up to 14 stations across the passband, picks out callsigns and labels them on the waterfall; "CQ only" filter
- AFC, ATC (automatic threshold correction for selective fading), Rev, auto baud rate and auto shift detection
- Crossed-ellipse tuning scope, SNR meter, and the radio's own S-meter, power and SWR via CAT
- Clickable callsigns in the receive text; CQ, RST and your own call highlighted

**A squelch that keeps the screen clean**
Text is printed only when:
1. the tones stand above the noise measured beside the signal (slider, in dB),
2. each tone actually keys on and off (a carrier or birdie sitting on a tone can never pass), and
3. characters arrive back to back, as real RTTY does (**Confirm 1–5** characters).

In testing this prints nothing on a dummy load or on birdies, while still copying weak signals down to about −8 dB SNR.

**Transmit**
- AFSK through the radio's USB sound card, with continuous-phase tones, 1, 1.5 or 2 stop bits, diddles and USOS
- Type-ahead transmit box; sent text is echoed in the receive window
- 12 editable macros on F1–F12 with `{MYCALL} {MYNAME} {MYQTH} {MYLOC} {CALL} {NAME} {RST} {SERIAL} {EXCH}`, plus `{TX}` / `{RX}`
- Net (transmit on the receive frequency), Auto RX, Auto CQ, Tune carrier (10 s limit) and a 5-minute transmit safety limit
- In I/Q mode the QMX is switched back to normal mode for each over, and the dial is moved automatically if the station is outside the transmit passband

**Radio control (CAT over Web Serial)**
- Frequency readout and band buttons (160–6 m), header ‹ › buttons, mouse wheel, arrow keys and a **Main Tuning** knob with step (1 Hz–10 kHz) and rate (1×–8×)
- **Centre:** clicking a station also moves the dial so it sits at 1500 Hz
- RF gain, AF (listen) volume with AGC, TX audio level
- PTT by CAT command, RTS, DTR, or the radio's own VOX

**Logging**
- Call, RST sent/received, exchange, name and serial number; dupe warning per band
- ADIF export

---

## Supported radios

| Radio | CAT | Notes |
|---|---|---|
| **QRP Labs QMX / QMX+** | Kenwood-style text | Full support including **I/Q mode** (`Q91;` / `Q90;`), RF gain in dB, S-meter in dB, power and SWR. Put the radio in DIGI mode. |
| **Yaesu FT-710** | Yaesu text (38400 baud, 2 stop bits) | Sets DATA-U on connect. In the radio menu set MOD SOURCE for DATA to USB. Use the **Enhanced** COM port. |
| **Icom IC-7300** | CI-V binary (115200 baud, address 94h) | Sets USB-D on connect. Set DATA MOD to USB in the radio menu. |

Other radios of the same families will often work:
- **Icom** (IC-705, IC-7610, IC-9700, IC-7100 …): choose IC-7300 and enter the radio's CI-V address in Settings.
- **Modern Yaesu** (FTDX10, FTDX101, FT-991A, FT-891 …): choose FT-710 and set the radio's CAT baud rate in Settings.

Older Yaesu radios with the 5-byte binary protocol (FT-817/818/857/897) are not supported.

---

## Getting started

1. Use **Chrome or Microsoft Edge** on Windows (Web Serial is needed for CAT; Firefox and Safari don't have it).
2. Connect the radio by USB. Close other programs that use its COM port (WSJT-X, PuTTY …), or give this program a different port (the QMX offers up to three).
3. Open the page and click **Start audio**. Allow microphone access: that is how the page hears the radio.
4. Click **Connect (CAT)** and choose the radio's COM port.
5. Open **⚙ Settings**: choose your radio, check the receive and transmit audio devices, and enter your call, name, QTH and locator.
6. Click a signal on the waterfall and watch the text appear.

**On an Android phone or tablet (experimental):** Chrome for Android usually has no Web Serial, so the program reaches the QMX over **WebUSB** instead, automatically. Connect the QMX with a USB-C OTG cable or adapter, open the page in Chrome and tap **Connect QMX (CAT)**. The status line then says *QMX (WebUSB) connected*. This works for the QMX (a standard USB serial device); the FT-710 and IC-7300 use a different USB serial chip and still need a PC. Whether the phone also offers the QMX's USB sound card for receive and transmit audio depends on the phone.

**Before transmitting the first time:** use a dummy load, set the TX level to about 50 %, and check that the radio keys up and returns to receive.

### Keyboard

| Key | Action |
|---|---|
| F1–F12 | Macros |
| Ctrl+Enter | Start / stop transmit |
| Esc | Abort transmit |
| ← → ↑ ↓ | Tune by one step (Shift = 10 steps) |

---

## Good to know

- **Settings and the log** are stored only in your own browser on your own PC.
- **Microphone permission:** when the file is opened from disk, Chrome may ask once per session. From the GitHub Pages address you can allow it permanently.
- **Listening:** tick "Listen on PC speakers". Receive audio is never sent back to the radio.
- **Squelch 0** shows everything raw, useful for very weak or unusual signals.

---

## Credits

Written by Paul, G4ADF / DJ0CU, with Claude (Anthropic).
Interface inspired by RTTY programs on the Mac and by my own **QMX Radio Room**.
QMX, QRP Labs, Yaesu, FT-710, Icom and IC-7300 are trademarks of their respective owners.
