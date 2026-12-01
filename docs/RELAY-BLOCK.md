# Relay Block Build-Out

Companion to [SPEC.md](SPEC.md) section 4.2. Two identical blocks (interior, exterior); only the enclosure and antenna placement differ. Draft v0.1, 2026-11-30.

Evidence labels: **Sourced** (linked vendor or official document), **Vendor claim** (reseller or integrator write-up), **Unverified / TBD** (inference or placeholder; confirm on the bench).

## 1. Build options

| Option | What it is | For | Against |
|---|---|---|---|
| A. Integrated ESP32-S3 relay board (recommended to prototype) | Waveshare [ESP32-S3-ETH-8DI-8RO](https://www.waveshare.com/esp32-s3-eth-8di-8ro-c.htm): 8 relays (1NO 1NC, 10 A at 30 VDC listed), 8 opto-isolated inputs (5-36 V), 7-36 V power screw terminal, ESP32-S3-WROOM-1U-N16R8 module, rail-mount ABS case. A -C variant adds an isolated CAN port. A 6-channel version also exists ([Waveshare](https://www.waveshare.com/product/esp32-s3-relay-6ch.htm)). | Wide input range, isolation, digital inputs usable for key-on, high beam, or reverse sense, no board design | Unused Ethernet and RS485; standby current not published; no obvious battery-voltage ADC |
| B. ESP32-slot relay board | eletechsup ES30E08 (8 x 10 A relays, 8 inputs, takes a 30-pin ESP32 module, 12/24 V). Vendor claim: 13 mA standby, 290 mA with all relays on ([listing](https://manuals.plus/ae/1005008082914332)). An ES30F27 variant lists 7 ADC inputs ([listing](https://www.amazon.com/eletechsup-Optocoupler-Programmable-Industrial-Automation/dp/B0GJ5KMRDH)). | Published standby figure, may expose ADC for voltage sense | Vendor claims only; ESP32 module is a plain 30-pin board (confirm it supports ESP-NOW with your firmware and has an antenna option) |
| C. Pure DIY | ESP32 dev board + 12 V opto-isolated 8-channel relay module + automotive 12 V to 5 V buck + voltage divider | Cheapest; full control | Most wiring; relay-module trigger polarity and boot-time GPIO glitches must be handled so relays do not chatter at power-up |
| D. Solid-state outputs | High-side MOSFET driver ICs instead of relays | No click, dimming, current sense, no contact wear | Custom PCB; revisit after v1 |

Recommendation: prototype one block on Option A (or B if its listing holds up), validate the protocol and power behavior, then decide whether to copy it or go to Option C for cost. Not decided; no prices were verified.

Alternative if the screen cannot be the CAN reader: Option A's -C variant has an isolated CAN port, so the interior block could read the bus instead.

## 2. Relay behavior rules

- Wire loads on the normally open contact. A dead block or lost power then means every output is off, which matches the "return all-off" rule in SPEC section 9.3.
- Relay contact rating: Waveshare lists 10 A at 30 VDC. Resistive DC ratings do not cover LED driver inrush or inductive loads ([reseller note](https://electropeak.com/waveshare-industrial-6-channel-esp32-s3-wifi-relay-module)). One integrator treats the 10 A relays as 5 A channels ([Sensa](https://sensa.systems/workshop/articles/ws-eth-8di-8ro/), vendor claim). Plan: derate to about 5 A continuous for LED loads; anything larger drives an external relay coil.
- Inductive load protection: when an output drives an external relay coil, add a flyback diode across that coil unless the relay already has one. Unverified / TBD: confirm on the winch and compressor relays that shipped with them.
- Coil holding current: all relays on is 290 mA on one vendor's board (vendor claim). Measure on the real board; it adds to standby draw whenever channels are held on.
- Boot glitches: configure relay output pins to a known-off state first thing in firmware, and verify with a scope or meter that no relay pulses when power is applied.

## 3. Power and protection (per block)

```
Battery +  --[main fuse near source]--+--[load bus fuse block]-- COM of each relay --> NO --> load
                                      |
                                      +--[3-5 A electronics fuse]--[reverse-polarity]--[TVS]--> board 7-36 V terminal
Battery -/chassis ground: single point; load returns go to chassis or the ground bus, never through the board
```

- Separate electronics feed (small fuse) from the load bus (fuse block). A failed load fuse must not drop the controller.
- Fuse every output at its COM feed, sized for the wire gauge, not the load. Wire gauge per fuse rating: TBD, fill in from the chosen standard (SAE, ISO, or ABYC) during detailed design.
- Add an external TVS and reverse-polarity protection on the electronics feed. Waveshare mentions isolation and protection circuits but does not specify load-dump handling for the power input; treat automotive transients as unaddressed.
- Voltage sense: take a dedicated sense wire from close to the battery fuse (not from the block's own load bus) through a divider, a small RC filter, and a clamp, into an ADC input. Option A: whether the 40-pin header exposes a usable ADC pin is TBD; fallback is an I2C ADC (such as an ADS1115) on the header. Option B's ES30F27 may expose ADC directly (vendor claim).
- Digital inputs (Option A): wire key-on, high-beam, and reverse sense as backups to the CAN signal; they accept 5-36 V.
- Standby: measure total current with outputs off and radio active. Target and budget TBD (SPEC section 13).

## 4. Radio and antenna

- The Waveshare listing names ESP32-S3-WROOM-1U as the default module. Confirm the board has an external antenna connector and use it: an antenna inside a metal or plastic-lined box will perform poorly.
- Plan: external 2.4 GHz antenna on a short pigtail through a bulkhead connector. Placement tested in the installed location (SPEC section 10).
- Keep the PCB or antenna keep-out clear of metal and wiring.

## 5. Enclosures and wiring

| Item | Interior block | Exterior block |
|---|---|---|
| Housing | Board's rail-mount ABS case inside a mounting box or panel | Sealed IP-rated enclosure with the board inside |
| Moisture | Normal | Breather/vent plug to prevent condensation; drip loops on all cable entries |
| Entries | Grommets or glands | Cable glands or sealed automotive connectors on every wire |
| Wiring | Ferrules on all screw-terminal wires; label every channel | Same, plus strain relief |
| Programming | USB-C reachable without opening the box (pass-through or access window) | Same |
| Temperature | TBD: confirm ratings of board, relays, and ESP32 module against cab and mounting location | Same; location choice drives this |

## 6. Per-block build list (no prices verified)

1. Relay board (Option A, B, or C).
2. External 2.4 GHz antenna, u.FL to SMA pigtail, bulkhead connector.
3. 8-position fuse block with negative bus; blade fuses for each channel.
4. Main fuse and holder, 3-5 A electronics fuse.
5. TVS diode and reverse-polarity protection for the electronics feed.
6. Voltage divider, filter, and clamp (and ADC if needed).
7. Flyback diodes for external relay coils.
8. Enclosure, glands or connectors, vent plug (exterior).
9. Wire, ferrules, terminals, labels.

## 7. Bench validation

1. Power on and power cycle 1,000 times; confirm no relay clicks at boot.
2. Measure standby current with the radio active and all outputs off; then with every channel on.
3. Apply a bench supply sweep: 16 V down through the cutoff and back; confirm cutoff, shed order, and all-off recovery.
4. Run each channel at its intended load; measure contact and terminal temperature after 30 minutes.
5. Measure LED driver inrush on each lighting load and compare to the relay's inrush limits.
6. Drive each external relay coil, check for voltage spikes without the flyback diode, and confirm with it.
7. Test the block inside its final enclosure at the installed position for radio dropouts.
