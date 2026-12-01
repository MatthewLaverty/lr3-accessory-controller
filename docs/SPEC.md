# LR3 Wireless Accessory Controller: Requirements and Design Spec

Vehicle: 2007 Land Rover LR3 SE (L319). Draft v0.2, 2026-11-30.

Evidence labels used below:
- **Sourced**: backed by a linked manufacturer or official document.
- **Community**: from forums only; not independently verified.
- **Unverified / TBD**: inference or placeholder; must be measured or confirmed on the truck.

---

## 1. Goals

1. A 5" touchscreen emulating an AUXBEAM/sPOD-style accessory panel, with no wires between display and relays.
2. Two wireless relay blocks (interior, exterior) controlled from one screen, invisible to the user, with any output assignable to any tile.
3. Inexpensive, built from off-the-shelf boards; relay blocks are DIY.
4. Always-on with a user-selectable low-voltage cutoff, graceful shutoff, and a safe, deliberate restart.

## 2. Loads

| Load | Notes |
|---|---|
| Various LED lighting | Under 10 A per output |
| Dual compressor | Switched through its existing high-current relay |
| Refrigerator | Existing relay; has its own internal low-voltage protection (TBD: confirm cutoff so thresholds do not conflict) |
| Harbor Freight Badlands 12000 winch | Controller power stays connected. The block switches only the receiver enable; in/out is controlled by the winch's own wireless remote, independent of this system |

Design rule: every output is limited to 10 A. Large loads are driven through their existing relays, so those outputs only supply a relay coil.

## 3. Architecture

| Node | Role |
|---|---|
| Screen | UI, CAN listener, vehicle-state broadcaster, config of tile layout |
| Interior block | Output state, timers, voltage monitoring, cutoff logic |
| Exterior block | Same as interior block; interchangeable firmware |

Principles:
1. Blocks own the truth for output state, timers, and the low-voltage cutoff.
2. The screen is a viewer and command sender. A dead screen must never leave blocks in an unsafe state.
3. Commands set an explicit state (never toggle) and are acknowledged by the application.
4. Everything the user sees as tile state is confirmed by the block.

## 4. Hardware

### 4.1 Screen
- Candidate: Waveshare ESP32-S3-Touch-LCD-5 (5" 800x480 capacitive; a 1024x600 variant exists) ([Waveshare](https://www.waveshare.com/product/esp32-s3-touch-lcd-5.htm)). Backup: Elecrow CrowPanel 5.0".
- Onboard CAN transceiver TJA1051T/3/1J on GPIO15 (TX) and GPIO16 (RX); 7-36 V power input; onboard 3.3 V LDO; onboard antenna ([Waveshare wiki](https://www.waveshare.com/wiki/ESP32-S3-Touch-LCD-5)).
- No external transceiver or 3.3 V buck is needed on the screen. Add a fuse, reverse-polarity protection, and a TVS diode.
- Keep the onboard CAN termination switch OFF (default). The LR3 bus is already terminated at two modules ([service document](https://www.scribd.com/document/757360331/Discovery-II-CAN-Bus-Diagnostics)); a third terminator mid-bus would load it.
- Keep the PCB antenna area clear of metal and plastic parts, per Waveshare.
- Unverified / TBD: deep-sleep current (not specified by Waveshare).

### 4.2 Relay blocks (x2)
Selected: Waveshare ESP32-S3-ETH-8DI-8RO for both blocks (see [RELAY-BLOCK.md](RELAY-BLOCK.md) for build options, protection, enclosure design, and bench validation). The exterior block (engine bay, about airbox height) is a trigger box driving the coils of existing relays; its antenna routes to the cabin side through the cabin air filter opening. Power is fed from 12 V into the board's 7-36 V terminal; no external buck converter.
- ESP32-class board with 8 outputs, each limited to 10 A, each individually fused.
- Each output drives a relay coil or a small LED load. Prefer high-side switching (automotive loads share chassis ground).
- Automotive-rated 12 V to 5 V buck converter, with TVS and reverse-polarity protection.
- Voltage sense input placed close to the battery fuse to avoid cable-drop error.
- Optional per-output current sensing (nice to have).
- Exterior block needs a sealed enclosure; antenna placement must be tested in the installed location (steel body attenuates 2.4 GHz).
- Unverified / TBD: standby current budget for always-on operation; vehicle-parked duration target.

## 5. CAN tap (ignition and vehicle state)

- Use the OBD2 port through a pass-through Y-cable or breakout so scan tools still work. No wire splicing.
- Listen-only mode on the ESP32 CAN controller: no transmit, no acknowledge.
- LR3 pin assignments: high-speed CAN on pins 6/14, medium-speed CAN on pins 3/11 ([service document](https://www.scribd.com/document/757360331/Discovery-II-CAN-Bus-Diagnostics)). Forum threads agree (**Community**: [LR3 forum](https://landroverforums.com/forum/lr3-28/u0167-code-hard-reset-not-fixing-issue-126203/page6/)).
- Medium-speed bus is the likely source of ignition/body status (the central junction box and instrument pack are on it; **Community**: [forum trace](https://landroverforums.com/forum/lr3-28/no-crank-no-start-126181/)). This is an inference, not verified.
- Pin 16 is permanent battery positive; there is no switched ignition pin to rely on.
- Unverified / TBD: bus speed, CAN message ID and bit that carries key position, whether any gateway blocks access. No documentation was found for the LR3.

### 5.1 CAN discovery plan
1. Log the bus with key off, accessory, on, cranking, and back to off. Also log with doors open and closed.
2. Identify a message that changes only with key position.
3. Record how long the bus takes to sleep after key off.
4. Keep a fallback: wired ignition sense from a switched fuse-box circuit, or charging-voltage inference.

## 6. User interface

- 5" screen, left rail with three controls: Config, Master on/off, Screen off.
- 8-10 tiles per page, swipe for a second page. Tiles are zone-assignable within a page.
- Each tile: title, representative icon, active and inactive state, color.
- Tile states: off, on, pending (command sent), stale (block not heard), unconfirmed (command failed), fault.
- Press and hold a tile: duration menu. Default is "until key off". Maximum 24 hours.
- Config: add and edit icons, color palette, order, page assignment, block and channel mapping, per-channel safety settings.
- Master on/off applies to every channel with "Include in master" checked (per channel).
- Screen off leaves all outputs as they are, blanks the display except one icon at a user-set brightness. Unverified / TBD: a wake tap must not trigger the tile under the finger.
- Readability: automatic brightness, night palette, glove-sized touch targets.
- Low-voltage warning screen (section 9.3).

## 7. Channel configuration

| Setting | Notes |
|---|---|
| Name, icon, color, page, position | Stored on screen |
| Block and output | Stored on screen |
| Type | Latching or timed; momentary reserved for future |
| Default duration | Until key off (default), or up to 24 h |
| Link-loss policy | Hold (default for all channels, including the winch enable); other policies available per channel |
| Include in master | Per-channel checkbox |
| High-load / external relay | Per-channel checkbox; selects the high-load cutoff profile (section 9.2) |

Safety settings (link-loss policy, high-load profile, thresholds) are stored on each block and versioned.

## 8. Timer rules

1. A timer is held on the block as time remaining, counted down on the block's own clock.
2. Maximum 24 hours.
3. Each key-on reloads the full configured duration for every timed item that is currently on. This lets the fridge run on a once-a-day drive.
4. When a timer expires the item goes off and stays off. A later key-on does not restart it.
5. "Until key off" items switch off at key off and are unaffected by rule 3.
6. Changing a duration while an item is running applies the new duration immediately and restarts the count.
7. A low-voltage shutoff clears all timers.
8. A block that missed a key-on detects it from the key-cycle counter in the next heartbeat. It reloads only items that are still on.
9. Remaining time is saved to flash on set and every 10 minutes (a crash costs at most 10 minutes of accuracy).

## 9. Power management

### 9.1 Standard cutoff
- User-selectable cutoff voltage, set on the screen, pushed to and enforced by each block.
- Qualifying time below threshold before shedding (starting guess about 10 s; to be tuned).
- Voltage is measured at each block.
- All channels shed together at the standard cutoff, except as noted for high-load channels.

### 9.2 High-load profile (winch enable, large-relay channels)
Selected per channel with the "High-load / external relay" checkbox.

| Setting | Behavior |
|---|---|
| Qualifying time | Longer than the standard channel; the screen's vehicle state selects an engine-running value or a shorter engine-off value |
| Hard floor voltage | Immediate cutoff (about 200 ms debounce) below this voltage, regardless of qualifying time |
| Fallback | If the heartbeat is lost, the block uses the engine-off values |

- Normal channels shed first on their shorter timer; this can relieve the sag before high-load channels trip.
- Unverified / TBD: qualifying times, hard floor value (placeholder about 9.5 V), and winch sag duration. Measure with a data log during real pulls, engine running and engine off, then set qualifying time to a typical pull plus margin.
- Log every sag event (minimum voltage and duration).

### 9.3 Shutoff, recovery, and warning
- On cutoff: all outputs off, all timers cleared, event recorded on the block (which block, minimum voltage, duration).
- Recovery: nodes power up when voltage stays above 12.5 V for a hold time (start at 60 s, to be tuned). This rejects the brief rebound after unloading or a jump start.
- After a low-voltage shutoff or any cold boot, every output returns OFF.
- On next power-up the screen shows: "Low voltage shutoff occurred, check equipment." It persists until acknowledged.
- A watchdog or software reset while voltage is fine restores the previous state. The block distinguishes this from a cutoff by its saved cutoff flag and reset reason.
- Restoring any state staggers outputs about 200 ms apart to limit inrush.
- Unverified / TBD: standby behavior and wake-up of the screen so it can read CAN while remaining always-on.

## 10. Wireless link

- Protocol: ESP-NOW, a connectionless Wi-Fi-based protocol ([Espressif](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/network/esp_now.html)). No pairing or connection state to go stale.
- Fixed Wi-Fi channel. No router or hotspot; the screen never joins a network.
- Limits: up to 20 paired devices, of which 7 can be encrypted by default (up to 17 by build setting). Packets up to 250 bytes (v1) or 1470 bytes (v2).
- Encryption: CCMP with a per-peer key; encryption of broadcast frames is not supported, so use encrypted unicast.
- Delivery: the send callback only confirms the MAC layer received the frame; the application layer is not guaranteed. The application must acknowledge and retry.
- Range: Espressif gives no ESP-NOW range figure. LR mode is documented with a 1 km line of sight claim ([Espressif Wi-Fi docs](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-guides/wifi-driver/overview.html)), but the ESP-NOW page does not say it applies. Test in the installed positions.
- Updates: USB only.

### 10.1 Messages
All encrypted unicast, with a protocol version byte.

| Message | Direction | When | Contents |
|---|---|---|---|
| Heartbeat | screen to each block | 1 per second | screen boot counter, sequence number, vehicle state, key-cycle counter, config version |
| Status | block to screen | on change plus 1 per second | actual output bitmap, faults, voltage, current if measured, timer remaining, block boot counter, cutoff state, config version |
| Command | screen to block | on button press | command ID, screen boot counter, sequence number, output, state, duration, time-to-live about 2 s |
| Command reply | block to screen | immediately | command ID, result (applied, rejected, stale) |
| Hello | either | on boot | identity, boot counter, protocol version |
| Snapshot | block to screen | on request or after Hello | full output and timer state |

The key-cycle counter increments on every key-on, so a block that missed a key-off or key-on still learns of it.

### 10.2 Failure and resync
| Event | Behavior |
|---|---|
| Screen sees no Status for 3 s | Tile shows stale (grey, hatched), not the last state |
| Command not acknowledged | 3 retries about 100 ms apart, then "unconfirmed" |
| Block sees 5 missed heartbeats | Applies each channel's link-loss policy (default hold); timers keep running |
| Late or duplicate command | Rejected by time-to-live and sequence number |
| Screen reboots | Hello, then Snapshot from each block; block state wins |
| Block reboots | Hello and Snapshot; screen re-sends safety config if versions differ |
| Link returns | Next Status or Heartbeat restores tiles; nothing is replayed |

### 10.3 Provisioning
Initial setup (USB or a short setup window) generates a network key and distributes it to each block. MAC list and keys are stored in flash. Adding or replacing a block repeats setup for that block only.

## 11. Off-the-shelf comparison

The [sPOD BantamX](https://www.amazon.com/BantamX-Controller-Integrated-Bluetooth-Off-Road/dp/B08BWRW82T) has 8 outputs rated 33 A each, a 3.5" touchscreen, and Bluetooth. Its [touchscreen stops working below 20 F](https://prinsu.com/product/spod-bantam-with-touchscreen/) and the [controller alone starts around $615](https://www.4x4spod.com/8-switch-systems/). It is the feature benchmark; it is out of budget for this project.

## 12. Test plan

1. CAN logging on the truck (section 5.1).
2. Bench: pull power on each node mid-command; repeat thousands of cycles.
3. Install-position radio test with the exterior block in its final enclosure; measure dropped packets.
4. Voltage logging during a real winch pull, engine on and off; set qualifying time and hard floor.
5. Low-voltage cycle test: bring a bench supply down through cutoff and back up; verify all-off recovery and warning screen.
6. Fridge cycle: confirm its internal cutoff versus ours, and that compressor start does not trip the cutoff falsely (needs a short averaging window).
7. Parked standby current measurement.

## 13. Open items

- CAN message for ignition (section 5).
- Standby current budget and parked-duration target.
- Cutoff voltage, qualifying times, hard floor, and recovery hold time (to be measured).
- Fridge internal cutoff voltage.
- Whether to add a wired ignition fallback.
- Output stage is relay-based for v1; solid-state outputs deferred to a later revision.
- Voltage-sense input: confirm ADC availability on the board header or add an I2C ADC.
- Exterior block: temperature ratings, fluid compatibility, antenna pass-through at the cabin air filter housing (see RELAY-BLOCK.md section 8.6).
- Optional later features: scenes and groups, current feedback, output dimming, output lockouts, phone app as second screen.
