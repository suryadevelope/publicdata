# EAGLE ARMY - Tactical GNSS & Multi-Slave Telemetry System
## Complete Technical Documentation

**Project Location:** `C:\Users\surya_prakash\Desktop\arduino_codes\eagle_army\`
**Date:** 19 Nov 2026

---

## 1. PROJECT OVERVIEW

EAGLE ARMY is a tactical command-and-control (C2) telemetry system. It consists of:

| Component | Role | Hardware |
|-----------|------|----------|
| **Master (ID 655)** | Central command node. Displays discovered slaves on a TFT dashboard, sends POOL (poll) requests over radio, receives slave position/PTT replies, and streams the slave table to an ESP32 gateway. | STM32 Nucleo-F411RE / F446RE + ILI9341 TFT + 4-AFSK radio audio modem |
| **Slave (ID 101+)** | Field node. Receives POOL requests, answers with PTT/LOC position reports over radio, has a GPS module, a manual PTT button, and a trigger input. | STM32 Nucleo-F411RE / F446RE + ST7789 TFT + GPS (TinyGPSPlus) + 4-AFSK radio audio modem |
| **ESP32 Gateway** | Wi-Fi hotspot access point that bridges the Master's radio-link telemetry to a web dashboard over HTTP/SSE/WebSocket/T TCP. | ESP32-WROOM + GPS + STM32 UART link |
| **Web Dashboard** | Browser-based tactical map showing Master (ID 655) and all received Slaves with live positions, health, PTT alerts, vectors, range rings, offline maps. | Any phone/laptop browser |

**Core purpose:** A master station polls multiple slave field nodes over a 4-AFSK audio radio link. Each slave replies with its GPS position and PTT status. The master collects all replies, shows them on its TFT screen, and forwards the full slave table to an ESP32 gateway which serves a real-time tactical web dashboard (map + telemetry + console) to operators.

---

## 2. TECHNOLOGY STACK

### 2.1 Firmware (Master + Slave)
| Technology | Purpose |
|------------|---------|
| **Arduino Framework (STM32)** | Application framework on ST STM32F411RE / F446RE Nucleo boards |
| **PlatformIO** | Build system, library management, multi-environment builds, unit tests |
| **C++ (gnu++17)** | Application language |
| **Adafruit GFX Library 1.12.6 + Adafruit BusIO 1.17.4** | Graphics primitives for the ILI9341 TFT (Master) |
| **TFT_eSPI 2.5.43 + patched Adafruit_ILI9341 1.6.4** | TFT drivers (Slave uses TFT_eSPI on ST7789; shared patched ILI9341 guards `wiring_private.h` for STM32 core) |
| **TinyGPSPlus 1.1.0** | NMEA-0183 GPS and GNSS/NAVIC parsing (Slave only) |
| **SoftwareSerial** | Send-only UART from Master to ESP32 gateway (9600 8N1) |
| **STM32 HAL (Low-level)** | ADC1 + DMA2 circular capture (RX audio), TIM2 (sample clock), TIM1 + DMA2 (PWM audio TX), GPIO, USART2 (USB Serial/ST-Link VCP) |

### 2.2 Radio Modem (Shared by Master + Slave)
| Technology | Detail |
|------------|--------|
| **Modulation** | 4-AFSK (4-tone Audio Frequency Shift Keying), phase-continuous, non-coherent detection |
| **Tones** | 1200 Hz, 1600 Hz, 2000 Hz, 2400 Hz (400 Hz spacing) |
| **Bit-to-tone mapping** | Coded bit pair (first coded bit = MSB): 00->1200Hz, 01->1600Hz, 10->2000Hz, 11->2400Hz |
| **FEC** | Rate-1/2 convolutional code, constraint length K=7, generators octal 171 (0x79) and 133 (0x5B), terminated with 6 tail bits, Viterbi decode (64 states) |
| **Interleaving** | Block interleaver: 12 rows x 53 columns (row-write, column-read) |
| **Frame** | 32-symbol preamble (alternating tones 0,3) + 8-sync word (0,1,3,2,1,0,2,3) + 318 data symbols = **358 symbols per frame** |
| **CRC** | CRC-16/CCITT-FALSE (poly 0x1021, init 0xFFFF, no reflection) over 39-byte body |
| **Profiles** | EAGLE_PROFILE 0..4: 400 / 1200 / 2400 / 200 / 100 baud. Default = **profile 4 = 100 baud** (slow-100), chosen because radios in AJ (anti-jamming / frequency-hopping) mode only locked at this slower rate. Frame airtime at 100 baud = ~3.58 s |

### 2.3 Web Dashboard (ESP32 + Python)
| Technology | Purpose |
|------------|---------|
| **ESP32 Arduino core 3.x** | Wi-Fi Access Point, DNS captive portal, UDP discovery, TCP server, HTTP + WebSocket + SSE |
| **ESP Async WebServer + AsyncTCP** | Asynchronous HTTP/WebSocket/SSE server on ESP32 |
| **TinyGPSPlus** | GPS/NAVIC parsing on ESP32 (master GPS) |
| **Python 3 + `websockets`** | `server.py`: HTTP (8080), WebSocket (8081), SSE (/api/stream), UDP discovery (4210), TCP client (5000), Simulation Mode |
| **Leaflet.js (bundled locally)** | Interactive tactical map (works offline via local vendor files) |
| **HTML5 / CSS3 / Vanilla JS** | Dashboard UI: master card, slave deck, map with markers/vectors/rings/trails, terminal console, offline map manager (IndexedDB tile cache) |
| **Web Audio API** | Tactical PTT alert tones (browser-side synthesizer) |
| **IndexedDB** | Persistent offline map tile storage in browser |

---

## 3. COMMUNICATION HARDWARE & WIRING

### 3.1 Master (Nucleo-F411RE) - Pinout

| Function | Arduino Pin | MCU Pin | Purpose |
|----------|-------------|---------|---------|
| TFT CS | D10 | PB6 | ILI9341 chip select |
| TFT DC | D9 | PC7 | ILI9341 data/command |
| TFT RST | D2 | PA10 | ILI9341 reset |
| TFT LED / Backlight | D5 | PB4 | TFT backlight |
| TFT MOSI | D11 | PA7 | Software SPI data out |
| TFT SCK | D13 | PA5 | Software SPI clock |
| TFT MISO | D12 | PA6 | Software SPI data in |
| Audio ADC input | A0 | PA0 = ADC1_IN0 | Receives radio audio (via bias network) |
| Radio PTT output | A5 | PC0 | HIGH while transmitting, LOW idle |
| Audio PWM output | D7 | PA8 = TIM1_CH1 | 4-AFSK audio transmit waveform |
| ESP32 Link TX | D4 | PB5 | SoftwareSerial TX -> ESP32 GPIO26 |
| ESP32 Link RX | A3 | PB0 | SoftwareSerial RX (unused, send-only link) |
| Button PREV | D3 | PB3 | Move focus / decrease value |
| Button NEXT | D6 | PB10 | Move focus / increase value |
| Button OK | A1 | PA1 | Select / open / start |
| Button BACK | A2 | PA4 | Return to dashboard / cancel pool |
| Button POOL | A4 | PC1 | POOL ALL from any screen (moved from D8 due to PWM noise) |
| USB Serial | USART2 | PA2/PA3 | ST-Link VCP at 115200 baud |

### 3.2 Slave (Nucleo-F411RE / F446RE) - Pinout

| Function | Arduino Pin | MCU Pin | Purpose |
|----------|-------------|---------|---------|
| TFT CS/DC/RST/BL/MOSI/SCK/MISO | D10/D9/D3/D5/D11/D13/D12 | - | ST7789 TFT via TFT_eSPI (User_Setup.h) |
| GPS UART RX | D2 | PA10 | GPS module NMEA input |
| GPS UART TX | D8 | PA9 | GPS module output (unused by slave) |
| PTT input | D4 | PB5 | Manual PTT button, active low |
| PTT output to radio | D6 | PB10 | Active low, idles HIGH; keys radio on addressed POOL |
| Response pin | A1 | PA1 | HIGH while slave frame is on air, LOW otherwise |
| Trigger input | A2 | PA2 | Active low; sends LOC burst for 5 s |
| Audio ADC input | A0 | PA0 = ADC1_IN0 | Receives radio audio (via bias network) |
| Radio PTT output | A5 | PC0 | (radio_tx.c) keys radio during TX |
| Audio PWM output | D7 | PA8 = TIM1_CH1 | 4-AFSK audio transmit waveform |
| USB Serial | USART2 | PA2/PA3 | ST-Link VCP at 115200 baud |

### 3.3 Master RX Audio Bias Circuit (custom cable)

```
Cable pin 2 (Slave TX AUDIO OUT) --- C3 (1 uF, + toward bias node) --- bias node --- R5 (1k) --- PA0 (A0)
                                                                       |
                                                                  R3 10k to 3V3
                                                                  R4 10k to GND
Cable pin 3 (GND) --------------------------------------------------- GND
```

- **C3** couples the incoming AC audio to the 1.65 V DC bias node. Positive toward the bias node.
- **Bias node** = R3/R4 divider = ~1.65 V. PA0 sits at 1.65 V with no signal.
- **Purpose:** Centers the AC audio within the ADC's 0-3.3 V range so the 12-bit ADC can sample both halves of the waveform. Never connect audio directly to PA0.
- **Verification:** Multimeter DC check before connecting: 3V3 pin = 3.30 V, bias node = 1.65 V +/- 0.1 V, PA0 = same. Cable pin 2 DC level must be below bias node voltage.

### 3.4 ESP32 Gateway - Pinout

| Function | GPIO | Purpose |
|----------|------|---------|
| GPS RX | GPIO16 | GPS module UART TX (Serial2) |
| GPS TX | GPIO17 | (unused) |
| STM32 AUX RX | GPIO26 | Receives STM32 snapshot telemetry at 9600 8N1 (UART1, RX-only) |
| Wi-Fi AP | - | Hotspot SSID `Allystar-XXXXXX`, password `GPS-XXXXXX!`, IP 192.168.4.1 |

### 3.5 Radio Hardware (assumed external)
- Both Master and Slave connect their audio TX (PA8 PWM) and RX (PA0 ADC) to external radios via the custom bias cable.
- **Full-duplex wiring assumed:** Master TX and RX must be separate audio paths. If both sides share one wire, the outputs will fight.
- PTT is keyed 120 ms (`kTxLeadMs`) before the first audio sample so the radio transmitter settles before the preamble is sent.

---

## 4. THE EAGLE RADIO PROTOCOL (SHARED BY MASTER + SLAVES)

### 4.1 Frame Structure (39-byte body, 358 symbols on air)

| Bytes | Field | Description |
|-------|-------|-------------|
| 0-3 | Sequence number | Little-endian uint32 |
| 4 | Payload length | 0..32 |
| 5-36 | ASCII payload | Zero-padded to 32 bytes |
| 37-38 | CRC-16/CCITT-FALSE | Over bytes 0-36, little-endian |

**FEC:** Rate-1/2 convolutional (K=7, gens 171/133 octal). 312 body bits + 6 tail = 318 input bits -> 636 coded bits -> interleaved 12x53 -> 318 symbols.

**On-air symbol sequence:** 32 preamble (alternating 1200/2400 Hz) + 8 sync (0,1,3,2,1,0,2,3) + 318 data = 358 symbols.

### 4.2 Application Messages (32-byte ASCII payload)

| Direction | Text Format | Meaning |
|-----------|-------------|---------|
| Master -> Slaves | `POOL 655 <first> <count> <stage>` | Poll request. Slaves with ID in [first, first+count) answer. stage=1,2,3 (staged), or omitted (un-staged). |
| Master -> Slaves (POOL ALL) | `POOL 655 ALL <stage>` | Every slave in ID range [100,110) answers. |
| Slave -> Master | `PTT <id> <lat> <lng>` | Position + PTT report, reply to a POOL, or manual PTT button press. |
| Slave -> Master | `LOC <id> <lat> <lng>` | Position report from A2 trigger burst (legacy, still parsed). |

- `lat`/`lng`: decimal degrees, exactly 5 decimals (e.g. `12.97160`, `-123.45678`). Internally int32 in units of 1e-5 degree.
- No fix = `0.00000 0.00000` (displayed but marked NO FIX).
- Master ID = 655. Slaves ignore POOL requests from any other sender.
- POOL ALL range: slave IDs [100, 110).

### 4.3 Master POOL Session Timing (default slow-100 profile, ~47.5 s total)

| Phase | Duration | Action |
|-------|----------|--------|
| Stage 1 (Tx1) | 3 s | Send POOL frame repeatedly (~1 frame at 100 baud) |
| Wait | 1 s | Silence |
| Stage 2 (Tx2) | 7 s | Send POOL frame repeatedly (~2 frames) |
| Stage 3 (Tx3) | 7 s | Send POOL frame repeatedly (~2 frames) |
| Listen window | 35 s | Receive slave PTT/LOC replies |

**Total:** ~47.5 s per session.

### 4.4 Slave Reply Schedule

After receiving a POOL frame, the slave schedules **6 PTT report bursts**, 5 s apart (`kPoolReplySpacingMs`). The first burst delay depends on the POOL stage:

| Stage | First reply delay | Purpose |
|-------|-------------------|---------|
| Stage 1 (3s pool) | 8800 ms | Lands just inside the master's 35 s listen window |
| Stage 2 (7s pool) | 4200 ms | |
| Stage 3 (7s pool, last) | 300 ms | Master listens from here |
| Un-staged (stage 0) | 5000 ms | After one request frame |

Each burst keys the radio (D6 LOW), sends one `PTT <id> <lat> <lng>` frame, then unkeys. The radio is never held keyed through silent gaps.

### 4.5 Master -> ESP32 Telemetry (send-only software UART, 9600 8N1)

Format (snapshot, newline-terminated):
```
SNAP,<seq>,<count>
S,<id>,<fix>,<lat>,<lng>,<ptt>,<health>,<age_ms>
...
END,<seq>
```
- `health`: 0=unknown, 1=responded, 2=missing
- `age_ms`: milliseconds since last LOC/PTT from that slave
- No slaves = `SNAP,<seq>,0\nNONE\nEND,<seq>\n`
- Sent when any station value changes, and re-sent at least every 1 second (`ESP32_LINK_PERIOD_MS=1000`)
- One byte per loop() pass (~1.0 ms at 9600 baud), so it never stalls the radio receiver

---

## 5. MASTER DETAILS (INDIVIDUAL)

**File:** `master/src/main.cpp` (plus supporting files listed below)

### 5.1 Purpose
The Master is the central command station. It:
- Displays a dashboard of discovered slave stations on an ILI9341 TFT (320x240 landscape)
- Lets the operator send POOL ALL (all slaves) or POOL specific ID ranges
- Receives slave LOC/PTT replies over the 4-AFSK radio link
- Maintains a station registry (up to 16 stations, sorted by ID)
- Streams the slave table to the ESP32 gateway for the web dashboard
- Logs everything to USB Serial at 115200 baud

### 5.2 Master ID
- `kMasterId = 655` (defined in `eagle_msg.h`)
- Slaves ignore POOL requests from any other sender

### 5.3 UI Screens
1. **Dashboard** - Toolbar (POOL ALL, SETTINGS, MASTER 655 badge), station cards (3 per page, paginated), status bar. Each card shows: Slave ID, Latitude, Longitude, status (RESPONDED=green / MISSING=red / NO FIX=amber / PTT PRESSED=red / age since last seen).
2. **Pool** - Progress bar + reply rows during a POOL session. Shows each replying slave's ID, position, and fix status as replies arrive.
3. **Settings** - Configure START ID and SLAVE COUNT (1-10) for ranged POOL.
4. **Detail** - Single-slave view with position, age, health, and OK=POOL THIS SLAVE button.

### 5.4 Buttons (5 push buttons, active low, 30 ms debounce)
| Button | Pin | Action |
|--------|-----|--------|
| PREV | D3 | Move focus left / decrease value |
| NEXT | D6 | Move focus right / increase value |
| OK | A1 | Select / open / start POOL |
| BACK | A2 | Return to dashboard / cancel pool |
| POOL | A4 | POOL ALL from any screen |

### 5.5 POOL Session Flow (Master side)
1. Operator presses POOL ALL (or OK on a station in Detail, or settings range POOL)
2. `pool::start()` or `pool::startAll()` is called
3. Phase = Sending, step = Tx1
4. Send POOL stage 1 frame repeatedly for 3 seconds
5. Wait 1 second
6. Send POOL stage 2 frame repeatedly for 7 seconds
7. Send POOL stage 3 frame repeatedly for 7 seconds
8. Phase = Listening for 35 seconds
9. Slaves reply with PTT reports during the listen window
10. Phase = Done, `finish_pool()` shows results on status bar

### 5.6 Station Registry
- Max 16 stations (`kMaxStations = 16`)
- Each station: id, fix flag, latE5, lngE5, seenMs, ptt flag, health (Unknown/Responded/Missing)
- Sorted by ID
- `noteReport()` adds new stations or updates existing ones on LOC/PTT receipt

### 5.7 ESP32 Telemetry Link (`esp32_link.cpp`)
- SoftwareSerial on D4 (TX) -> ESP32 GPIO26 (RX), 9600 baud, 8N1, send-only
- Snapshot format: `SNAP,seq,count` / `S,id,fix,lat,lng,ptt,health,age_ms` / `END,seq`
- Sent when station data changes OR every 1 second (periodic)
- One byte per loop() pass, never blocks the radio receiver
- `seq` increments per snapshot; ESP32 can discard snapshots where END seq != SNAP seq

### 5.8 Receiver (`rx_app.cpp` + `adc_capture.cpp`)
- ADC1 on PA0, 12-bit, triggered by TIM2 at sample rate (48000 Hz default)
- DMA2 Stream0 circular buffer, 32768 samples (682 ms at 48 kHz)
- Bias check for 500 ms at boot: DC level must be 1.35-2.25 V (nominal 1.65 V) or reception is disabled
- 4-AFSK demodulator: DC removal, tone correlation, symbol timing, preamble+sync search, Viterbi FEC decode, CRC check
- Receiver muted while Master is transmitting (PTT HIGH)

### 5.9 Transmitter (`radio_tx.cpp` + `hw_audio_out.cpp`)
- PA8 / TIM1_CH1 PWM, DMA2 Stream5 double-buffered, 48 kHz sample rate
- PTT (A5/PC0) goes HIGH 120 ms before first audio sample, stays HIGH during frame, goes LOW after
- Frame build: sequence + payload + CRC -> convolutional FEC -> interleave -> symbols -> PWM waveform
- Non-blocking: `radio_tx_start()` returns immediately, `radio_tx_poll()` must be called from loop()

### 5.10 Display (`display.cpp`)
- ILI9341 via software SPI (CS=D10, DC=D9, RST=D2, MOSI=D11, SCK=D13, MISO=D12)
- Eagle splash (5 s) + loading ring (~4.5 s) at boot
- Dashboard drawn with Adafruit_ILI9341 + Adafruit_GFX
- Pool screen drawn completely BEFORE TX starts (software SPI redraws are slow and would block the ADC ring)
- Pool rows repainted only after complete CRC-valid frames, never during a frame

### 5.11 Main Loop Sequence (Master)
```
loop():
  1. radio_tx_poll()          - check if TX frame finished
  2. rx_app_set_muted(tx_busy) - mute RX while TX
  3. rx_app_poll()            - read ADC DMA, demodulate, parse frames
  4. handle_radio_events()    - process LOC/PTT events, update UI
  5. pool::poll()             - advance POOL session state machine
  6. finish_pool() if Done    - show results, return to dashboard
  7. pool_ui_poll()           - advance progress bar (Pool screen)
  8. [AUTO_POOL bench]        - automatic POOL timing
  9. Serial command 'p'       - manual POOL ALL via USB serial
  10. handle_key(buttons_poll()) - process button presses
  11. Dashboard status refresh (1 s tick) - refresh card status text
  12. esp32_link_poll()       - send one byte of ESP32 snapshot
```

---

## 6. SLAVE DETAILS (INDIVIDUAL)

**File:** `slave/src/main.cpp` (plus supporting files)

### 6.1 Purpose
The Slave is a field node. It:
- Receives POOL requests from the Master over 4-AFSK radio
- Answers addressed POOLs with PTT position reports (6 bursts, 5 s apart)
- Has a manual PTT button (D4) that sends a PTT report to the Master
- Has a trigger input (A2) that sends a 5-second LOC burst
- Displays GPS position and last POOL status on a ST7789 TFT
- Keys its radio PTT output (D6, active low) when transmitting

### 6.2 Slave ID
- Default `EAGLE_SLAVE_ID = 101` (overridable with `-DEAGLE_SLAVE_ID=<n>`)
- Must be unique on the channel
- POOL ALL range: IDs [100, 110)

### 6.3 Slave Behavior

#### 6.3.1 Receiving POOL Requests
When a `POOL 655 <first> <count> <stage>` frame is received:
1. Check `req.master == 655` (ignore other masters)
2. Check if this slave's ID is in range `[first, first+count)` or POOL ALL range `[100,110)`
3. If in range: clear old pending replies, schedule 6 PTT report bursts starting at stage-dependent delay after the end of the received frame
4. If not in range: log "NOT IN POOL", no reply
5. RX_ONLY build: log but never key radio or reply (for bench testing)

#### 6.3.2 Reply Schedule
The slave derives timing from the receiver's sample counter (`endSample`), not from when the loop pops the event. This keeps reply slots aligned with the Master's listen window even if the slave's display is slow.

6 bursts at 5 s intervals:
- Burst 1: stage-dependent delay (300-8800 ms)
- Bursts 2-6: +5000 ms each

Each burst:
1. `on_ptt_press()`: key radio (D6 LOW), set response pin (A1 HIGH)
2. `enqueue(PTT, dueMs)`: queue the PTT frame
3. `service_tx()`: build `PTT <id> <lat> <lng>` frame, `radio_tx_start()`
4. Frame transmits (~3.58 s at 100 baud)
5. `radio_tx_poll()` detects drain, unkeys radio (D6 HIGH, A1 LOW)
6. Next burst after 5 s

#### 6.3.3 Manual PTT Button (D4)
- Active low, 40 ms debounce
- Press -> `on_ptt_press()`: key radio, queue PTT frame, send via normal TX path

#### 6.3.4 Trigger Input (A2)
- Active low, falling edge starts 5-second burst window (`EAGLE_BURST_MS = 5000`)
- Keys radio and sends LOC frames back-to-back until window closes
- Used for manual position beaconing

#### 6.3.5 GPS Position
- GPS module on USART1: PA10 (RX, D2) / PA9 (TX, D8), 115200 baud
- TinyGPSPlus parses NMEA RMC/GGA NAVIC
- Position in int32 degrees * 1e5
- Fix valid for 5000 ms (`kGpsFixMaxAgeMs`)
- No fix = send `0.00000 0.00000` sentinel (still a valid reply)
- `EAGLE_FIXED_POSITION=1` build: report fixed coordinates (12.97160, 77.59460) for bench tests

### 6.4 Slave PTT Output
- `EAGLE_PTT_OUT_PIN = D6 / PB10`, active low, idles HIGH
- Keyed LOW by addressed POOL, held for at least `EAGLE_PTT_OUT_HOLD_MS = 3000` ms
- Held until reply stream is over AND hold time elapsed
- `service_ptt_out()` manages release timing

### 6.5 Response Pin
- `EAGLE_RESPONSE_PIN = A1 / PA1`
- HIGH only while slave's frame is on air, LOW otherwise
- Driven directly in `loop()`: `digitalWrite(EAGLE_RESPONSE_PIN, radio_tx_busy() ? HIGH : LOW)`

### 6.6 Slave UI (`slave/src/display.cpp`)
- ST7789 TFT via TFT_eSPI, 320x240 landscape, white theme
- Eagle splash (5 s) + loading ring at boot
- Home page:
  - Header: "EAGLE SLAVE" + ID badge
  - GPS PANEL: FIX/NO FIX/SEARCHING pill, Latitude, Longitude, age
  - POOL PANEL: WAITING / RECEIVED (reply in X s / Sending reply) / NOT IN POOL
- Fields redrawn only when text/color changes (no flicker)

### 6.7 Main Loop Sequence (Slave)
```
loop():
  1. radio_tx_poll()          - check if TX frame finished
  2. rx_app_set_muted(tx_busy) - mute RX while TX
  3. rx_app_poll()            - read ADC DMA, demodulate, parse frames
  4. gps_poll()               - read GPS NMEA
  5. rx_app_take_event()      - if POOL: on_pool() to schedule replies
  6. service_ptt()            - debounce manual PTT button (D4)
  7. service_trigger()        - debounce trigger input (A2), start LOC burst
  8. service_pool_reply()     - send scheduled PTT bursts (6 x 5 s)
  9. service_burst()          - queue LOC frames while A2 burst active
  10. service_tx()            - send earliest due queued message (one frame at a time)
  11. digitalWrite(RESPONSE_PIN, tx_busy) - response LED/PTT indicator
  12. service_ptt_out()       - manage PTT output hold/release (D6)
  13. Serial command 'p'      - manual PTT via USB serial
  14. Home page refresh (250 ms) - update TFT with GPS + POOL state
```

### 6.8 Slave Source Files
| File | Purpose |
|------|---------|
| `main.cpp` | Main logic: POOL handling, PTT button, trigger, TX queue, GPS, display |
| `rx_app.cpp` / `rx_app.h` | 4-AFSK receiver (shared with Master) |
| `adc_capture.cpp` / `adc_capture.h` | ADC DMA capture (shared with Master) |
| `radio_tx.cpp` / `radio_tx.h` | 4-AFSK transmitter (shared with Master) |
| `hw_audio_out.cpp` / `hw_audio_out.h` | PWM audio output via TIM1+DMA (shared) |
| `gps_nmea.cpp` / `gps_nmea.h` | GPS NMEA parsing via TinyGPSPlus |
| `display.cpp` / `display.h` | ST7789 TFT UI (white theme) |
| `include/tft_compat.h` | Supplies `ltoa()` for TFT_eSPI on STM32 core |
| `platformio.ini` | Build config (F411RE default, F446RE, bench envs) |

---

## 7. ESP32 GATEWAY & WEB SERVER DETAILS

### 7.1 Purpose
The ESP32 creates a Wi-Fi hotspot and serves the tactical web dashboard. It bridges:
- **STM32 Master UART** (snapshot telemetry at 9600 baud on GPIO26) -> JSONL "stations" events
- **GPS module** (NMEA on GPIO16) -> JSONL "gps" events
- **Web clients** (HTTP/SSE/WebSocket) -> real-time dashboard updates

### 7.2 Network Services
| Service | Port | Protocol | Purpose |
|---------|------|----------|---------|
| Wi-Fi AP | - | - | Hotspot `Allystar-XXXXXX`, IP 192.168.4.1 |
| DNS captive portal | 53 | UDP | All DNS names resolve to ESP32 (any URL opens dashboard) |
| UDP Discovery | 4210 | UDP | Responds to `ESP32_DISCOVER` broadcast with device JSON |
| TCP Data/Control | 5000 | TCP | `SUBSCRIBE`, `PING` (every 5 s), `UNSUBSCRIBE`, `HELLO` |
| HTTP Dashboard | 80 | HTTP | Serves index.html, app.js, style.css, Leaflet (gzip, from flash) |
| SSE Stream | 80 | HTTP | `/api/stream` Server-Sent Events |
| WebSocket | 8081 | WebSocket | Real-time bidirectional (with SSE fallback) |
| HTTP API | 80 | HTTP | `/api/status`, `/api/logs`, `/api/discover`, `/api/connect`, `/api/disconnect`, `/api/command`, `/api/simulation` |

### 7.3 STM32 Snapshot Parser (`esp32_code.ino`)
The ESP32 receives newline-terminated lines from the STM32 on UART1 (GPIO26, 9600 8N1, RX-only):

```
SNAP,<seq>,<count>
S,<id>,<fix>,<lat>,<lng>,<ptt>,<health>,<age_ms>
...
END,<seq>
```

- Lines are assembled into a buffer until `\n`
- `SNAP,` starts a snapshot; `S,` lines append stations; `END,` validates (seq must match, count must match station count) and commits
- `NONE` = empty snapshot (no slaves)
- Invalid/corrupt snapshots are dropped
- Lines outside a snapshot are forwarded as generic `"uart"` records
- Valid snapshots are broadcast as `"stations"` events to all connected web clients

### 7.4 JSONL Event Types (ESP32 -> Web Client)
| Type | Fields | Meaning |
|------|--------|---------|
| `gps` | lat, lon, alt_m, speed_kmph, satellites, age_ms, uptime_ms, updated_at | Master GPS position |
| `stations` | seq, count, stations[], uptime_ms, all_slaves[] | Slave table snapshot from STM32 |
| `device` | id, name, tcp_port, http_port, discovery_port | Gateway device info |
| `subscribed` | ok, format | TCP SUBSCRIBE confirmation |
| `uart` | data | Raw STM32 UART lines (non-snapshot) |
| `log` | time, kind, content | Console log entries |
| `status` | connection_status, target_ip, target_port, ... | Full hub snapshot |

### 7.5 Web Dashboard (`webpage/`)
- **index.html**: Tactical layout with master card, slave deck, map, terminal drawer, offline map manager modal, discovery modal
- **app.js**: All client logic:
  - `TacticalAudio` - Web Audio API PTT alert tones (sawtooth 1400->800 Hz)
  - `EagleOfflineDB` - IndexedDB offline tile cache (ZIP/folder import, pre-cache, custom server)
  - `OfflineTileLayer` / `TacticalGridLayer` - Leaflet layers for offline maps
  - `TacticalMapController` - Leaflet map with master beacon, slave markers, vectors, range rings (100/300/500 m), trails, tooltips
  - `TelemetryClient` - WebSocket (primary) with SSE fallback, auto-reconnect every 4 s
  - PTT alert banner: red pulsing banner when any slave has `ptt=1`
  - Hotspot detection: auto-switches to offline tiles/tactical grid on ESP32 AP (192.168.4.x)
- **style.css**: White tactical theme, glassmorphism, radar pulses, PTT alerts, custom markers
- **server.py** (Python alternative): Same API on localhost:8080 + WebSocket :8081, plus Simulation Mode (mock data) and UDP auto-discovery

### 7.6 Data Flow: Master -> Web Browser
```
STM32 Master
  (pool::noteReport updates station table)
        |
        | SoftwareSerial 9600 8N1 (D4 -> GPIO26)
        v
ESP32 Gateway (UART1 RX)
  (parse SNAP/S/END snapshot)
        |
        | Wi-Fi AP / HTTP / WebSocket / SSE
        v
Web Browser (phone/laptop on hotspot)
  (Leaflet map shows Master + Slaves, PTT alerts, terminal)
```

---

## 8. DATA SENDING & RECEIVING SEQUENCE (COMPLETE)

### 8.1 Master-to-Slave (POOL Request)
```
1. Operator presses POOL ALL or OK on a station
2. pool::start() / pool::startAll() builds PoolRequest {master=655, first, count, stage}
3. eagle::msg_format_pool() -> "POOL 655 101 5 1" (ASCII, <=32 bytes)
4. eagle::frame_build(): seq + len + payload + CRC16 -> 39-byte body
5. FEC encode (rate 1/2, K=7): 318 bits -> 636 coded bits
6. Interleave (12x53): row-write, column-read
7. Map bit pairs to 4-AFSK tones (1200/1600/2000/2400 Hz)
8. Build 358-symbol frame: 32 preamble + 8 sync + 318 data
9. radio_tx_start(): PTT (A5) goes HIGH
10. Wait kTxLeadMs = 120 ms for radio to settle
11. hwAudioStart(): DMA plays PWM waveform on PA8 (TIM1_CH1)
12. Frame on air for ~3.58 s (at 100 baud)
13. radio_tx_poll() detects DMA drain, PTT goes LOW
14. Master mutes RX during TX (rx_app_set_muted(true))
```

### 8.2 Slave-to-Master (PTT Reply)
```
1. Slave receives POOL frame (RX demodulator: DC removal -> tone correlation -> sync search -> Viterbi -> CRC)
2. msg_parse() -> "POOL 655 <first> <count> <stage>"
3. Check master==655, check ID in range
4. Compute reply delay from stage (300/4200/8800 ms) using endSample timestamp
5. Schedule 6 PTT bursts at 5 s intervals
6. For each burst:
   a. on_ptt_press(): PTT_OUT (D6) goes LOW, RESPONSE (A1) goes HIGH
   b. msg_format_position() -> "PTT 101 12.97160 77.59460"
   c. Build frame (FEC + interleave + tones), radio_tx_start()
   d. DMA plays waveform on PA8 (~3.58 s at 100 baud)
   e. radio_tx_poll(): PTT_OUT goes HIGH, RESPONSE goes LOW
   f. Wait 5 s, next burst
7. Master receives PTT frame during listen window:
   a. ADC DMA captures audio on PA0
   b. Demodulator decodes frame, CRC check
   c. msg_parse() -> "PTT 101 12.97160 77.59460"
   d. pool::noteReport(): update/add station, health=Responded, mark in session replies
   e. RxEvent queued -> handle_radio_events() updates TFT card + pool row
   f. esp32_link: station changed -> build new snapshot -> send to ESP32
```

### 8.3 Master-to-ESP32 Telemetry
```
1. pool::noteReport() updates station table (new position, health change, etc.)
2. esp32_link_poll() called every loop()
3. snapshot_signature() detects change (or 1 s period elapsed)
4. build_snapshot(): SNAP,seq,count / S,id,fix,lat,lng,ptt,health,age_ms / END,seq
5. SoftwareSerial writes one byte per loop() pass (~1 ms/byte at 9600 baud)
6. finish_snapshot(): flush, end(), begin() restore baud, stopListening()
7. ESP32 receives lines on UART1 GPIO26
8. ESP32 parser assembles SNAP/S/END, validates seq/count match
9. ESP32 commits station table to hub, broadcasts "stations" JSONL event
10. WebSocket/SSE clients receive event, app.js updates map + slave deck
```

### 8.4 Master-to-Web GPS (via ESP32)
```
1. ESP32 reads GPS NMEA on Serial2 (GPIO16, 115200 baud)
2. TinyGPSPlus encodes, location.isUpdated() triggers publishGpsRecord()
3. Build "gps" JSON: lat, lon, alt_m, speed_kmph, satellites, age_ms, uptime_ms
4. Send to TCP subscribers + broadcast "gps" event to WebSocket/SSE clients
5. Web browser shows Master position on map + metrics card
```

---

## 9. TESTING STATUS & BUILD ENVIRONMENTS

### 9.1 Master Build Environments (`master/platformio.ini`)

| Environment | Board | Purpose |
|-------------|-------|---------|
| `nucleo_f411re` | Nucleo-F411RE | Default production build (upload to COM16, ST-Link serial pinned) |
| `nucleo_f411re_autopool` | Nucleo-F411RE | Auto POOL 101 after boot (bench turnaround measurement) |
| `nucleo_f411re_autopool_burst` | Nucleo-F411RE | Auto POOL + repeat frame for 5 s (pair with slave rxonly) |
| `nucleo_f411re_autopool_10s` | Nucleo-F411RE | Auto POOL once per minute (10 s slave TX + 35 s listen = 52.4 s window) |
| `nucleo_f446re` | Nucleo-F446RE | Second board (same firmware, REPLACE_WITH_* values needed) |
| `native` | Host PC | Unit tests with Unity test framework |

### 9.2 Slave Build Environments (`slave/platformio.ini`)

| Environment | Board | Purpose |
|-------------|-------|---------|
| `nucleo_f411re` | Nucleo-F411RE | Default slave build (ID 103, monitor COM11) |
| `nucleo_f411re_txburst` | Nucleo-F411RE | TX burst bench probe |
| `nucleo_f411re_rxtrace` | Nucleo-F411RE | Timestamp every RX state transition |
| `nucleo_f411re_rxonly` | Nucleo-F411RE | Receive POOLs but never reply (for master coverage test) |
| `nucleo_f411re_tx10s` | Nucleo-F411RE | RX trace + 40 s POOL reply stream |
| `nucleo_f446re` | Nucleo-F446RE | Actual slave board (F446RE, ID 101, COM17) |
| `nucleo_f446re_rxtrace` | Nucleo-F446RE | F446RE RX trace |

### 9.3 Test Vectors
- `tools/eagle_ref.py` - Independent Python model (not derived from C++)
- Generates `lib/eagle_proto/eagle_vectors.h` with body bytes and all 358 symbols for 3 messages
- C++ protocol and FEC unit tests assert reproduction of these vectors
- Host tests: `pio test -e native`

### 9.4 Rate Budget Summary (`docs/RATE_BUDGET.md`)
| Profile | Baud | Coded bit/s | Frame duration | Net body rate | Net payload (32 B) |
|---------|------|-------------|----------------|---------------|-------------------|
| proto-400 | 400 | 800 | 0.895 s | 348 bit/s | 286 bit/s |
| eval-1200 | 1200 | 2400 | 0.298 s | 1046 bit/s | 858 bit/s |
| eval-2400 | 2400 | 4800 | 0.149 s | 2093 bit/s | 1716 bit/s |
| slow-200 | 200 | 400 | 1.79 s | - | - |
| slow-100 | 100 | 200 | 3.58 s | - | - |

- Default = slow-100 (100 baud) - only rate that worked with radios in AJ mode
- eval-2400 fails: 400 Hz tone spacing is only 0.17 cycle per symbol at 2400 baud
- Customer "2400 bps" likely means coded bit rate = 1200 baud (eval-1200)

### 9.5 Hardware Verification Checklist (`docs/HARDWARE_RX.md`)
Before connecting cable (multimeter DC):
- [ ] 3V3 pin = 3.30 V +/- 0.1 V
- [ ] Bias node (R3/R4/R5 junction) = 1.65 V +/- 0.1 V
- [ ] PA0 reads same as bias node (R5 carries no DC)
- [ ] Cable pin 2 DC level below bias node voltage
- [ ] Connect GND first, then pin 2
- [ ] AC swing at PA0 inside 0-3.3 V (< 3.0 Vpp) during transmit

Runtime checks:
- [ ] `[ADC] bias=1.652 V ... -> bias OK, reception ENABLED`
- [ ] `clip=` stays 0 (ADC rails not reached)
- [ ] `ovr=` stays 0 (no DMA overruns)
- [ ] Sample clock: 48007.7 Hz (+160 ppm from 48 kHz), absorbed by timing tracker

---

## 10. FILE STRUCTURE SUMMARY

```
eagle_army/
├── master/                          # STM32 Master firmware (ID 655)
│   ├── src/
│   │   ├── main.cpp                 # UI, buttons, POOL sessions, main loop
│   │   ├── rx_app.cpp/h             # 4-AFSK receiver application layer
│   │   ├── pool.cpp/h               # Slave registry + POOL state machine
│   │   ├── radio_tx.cpp/h           # 4-AFSK transmitter
│   │   ├── adc_capture.cpp/h        # ADC1+DMA circular capture
│   │   ├── hw_audio_out.cpp/h       # PWM audio output (TIM1+DMA)
│   │   ├── esp32_link.cpp/h         # Send-only UART to ESP32 gateway
│   │   ├── buttons.cpp/h            # 5 push buttons (debounced)
│   │   └── display.cpp/h            # ILI9341 TFT UI + eagle splash
│   ├── include/README
│   ├── lib/eagle_proto/             # Shared protocol (copy to slave unchanged)
│   │   ├── eagle_config.h           # Tones, FEC, frame, profiles, timing
│   │   ├── eagle_msg.cpp/h          # Application messages (POOL/LOC/PTT)
│   │   ├── eagle_frame.cpp/h        # Frame build (seq+len+payload+CRC)
│   │   ├── eagle_modem.cpp/h        # Modem (symbols, tones)
│   │   ├── eagle_rx.cpp/h           # Receiver (demodulator, Viterbi)
│   │   ├── eagle_fec.cpp/h          # Convolutional FEC + interleaver
│   │   ├── eagle_tonegen.cpp/h      # Tone generator
│   │   └── eagle_vectors.h          # Test vectors (Python-generated)
│   ├── docs/
│   │   ├── PROTOCOL.md              # Protocol specification
│   │   ├── HARDWARE_RX.md           # RX wiring, bias, verification
│   │   ├── ESP32_LINK.md            # Master->ESP32 telemetry link
│   │   └── RATE_BUDGET.md           # Rate calculations, profiles, performance
│   ├── platformio.ini               # Build config
│   └── tools/stlink_serial.py       # ST-Link serial pinning script
├── slave/                           # STM32 Slave firmware (ID 101+)
│   ├── src/
│   │   ├── main.cpp                 # POOL handling, PTT, trigger, GPS, TX queue
│   │   ├── rx_app.cpp/h             # Receiver (shared with master)
│   │   ├── adc_capture.cpp/h        # ADC capture (shared)
│   │   ├── radio_tx.cpp/h           # Transmitter (shared)
│   │   ├── hw_audio_out.cpp/h       # PWM output (shared)
│   │   ├── gps_nmea.cpp/h           # GPS NMEA parsing (TinyGPSPlus)
│   │   └── display.cpp/h            # ST7789 TFT UI (white theme)
│   ├── include/tft_compat.h         # ltoa() for TFT_eSPI on STM32
│   ├── lib/User_Setup.h             # TFT_eSPI pin config (ST7789)
│   └── platformio.ini               # Build config
├── esp32_code/                      # ESP32 Wi-Fi gateway
│   ├── esp32_code.ino               # Hotspot, GPS, UART bridge, web server
│   └── web_assets.h                 # Packed dashboard (generated by build script)
└── webpage/                         # Web dashboard source
    ├── index.html                   # Tactical dashboard HTML
    ├── app.js                       # Client logic (map, telemetry, console, offline maps)
    ├── style.css                    # White tactical theme CSS
    ├── server.py                    # Python server (HTTP/SSE/WebSocket/TCP + Simulation)
    ├── allystar_gateway_client.py   # CLI reference client
    ├── build_esp32_assets.py        # Packs dashboard into web_assets.h
    ├── vendor/leaflet/              # Leaflet.js (bundled for offline use)
    └── README.md                    # Web dashboard documentation
```

---

## 11. HOW IT WORKS - END-TO-END SUMMARY

1. **Boot:** Master and Slave both boot, show eagle splash + loading screen on TFT, initialize radio (ADC RX + PWM TX), check ADC bias, start listening.

2. **Discovery:** Operator presses POOL ALL on Master. Master sends 3 staged POOL frames (3s + 7s + 7s) over radio.

3. **Slave Reception:** Each slave in range receives the POOL, checks it's from master 655 and its ID is included, then schedules 6 PTT reply bursts timed to land in Master's 35 s listen window.

4. **Slave Reply:** Each slave keys its radio (D6 LOW), sends `PTT <id> <lat> <lng>` (~3.58 s at 100 baud), unkeys. Repeats 6 times at 5 s intervals.

5. **Master Reception:** Master receives PTT frames during listen window, updates station registry (position, health=Responded), shows on TFT cards/pool rows.

6. **Telemetry Forwarding:** Master detects station table changed, builds snapshot `SNAP/S/END`, sends byte-by-byte via SoftwareSerial to ESP32 GPIO26.

7. **Web Dashboard:** ESP32 parses snapshot, broadcasts `"stations"` JSONL event via WebSocket/SSE. Browser app.js updates map markers, slave deck, PTT alerts, vectors, range rings.

8. **Continuous:** Master re-sends snapshot every 1 second. GPS position from ESP32's GPS module is streamed as `"gps"` events. Operator can pool individual slaves from Detail screen. Manual PTT buttons on slaves send immediate reports.

---

## 12. KEY DESIGN DECISIONS

| Decision | Reason |
|----------|--------|
| 100 baud default (slow-100) | Only rate that locked with radios in AJ (frequency-hopping) mode |
| 358-symbol frames with preamble+sync | Robust sync detection under poor conditions |
| Rate-1/2 convolutional FEC (K=7) + Viterbi | Error correction for noisy radio channel |
| Block interleaver 12x53 | Spreads burst errors across the codeword |
| Reply timing from `endSample` (not loop pop time) | Prevents slow display updates from shifting reply slots out of listen window |
| Pool screen drawn fully before TX | Software SPI redraws block loop for hundreds of ms, would cause ADC overruns |
| 32768-sample ADC ring (682 ms) | Tolerates ~512 ms of loop blocking without losing samples |
| Send-only ESP32 link, 1 byte/loop | Never stalls radio receiver or UI |
| PTT keyed 120 ms before audio | Radio transmitter settling time prevents preamble clipping |
| Slave replies 6 bursts at 5 s intervals | Ensures at least one reply lands in listen window despite collisions |
| Full-duplex assumed (separate TX/RX audio paths) | Prevents output fight when both sides share one wire |

---

**End of Documentation.** This document covers all aspects of the EAGLE ARMY project individually for Master and Slaves, including technology, hardware, wiring, protocol, data sequences, web server handling, and testing status.
