# DIY Bitcoin Miner & 4× BM1397 (Compac F–Class) Board Design Notes

This repository document compiles research, build guides, and electrical architecture notes for optimizing GekkoScience USB miners, building open-source Bitaxe miners, and designing a custom 4-chip BM1397 single-board Bitcoin miner.

---

## 1. Optimizing GekkoScience Miners (`kanoi/cgminer`)

### Why a New Mining Program Won't Beat `kanoi/cgminer`
* **Hardware Bottleneck:** All SHA-256 hashing occurs inside the physical Bitmain ASIC chip on the stick (e.g., BM1397 on the Compac F, BM1370 on the Compac A2). The host software only fetches work from the pool, passes it over USB, and submits valid shares.
* **Near-Hardware Limit:** `kanoi/cgminer` (v4.13.5) is written in C with low-level USB drivers tailored specifically for GekkoScience hardware.
* **Security:** Unofficial third-party forks (e.g., `wareck/cgminer-gekko`, `W1T3H4T/cgminer-Raspi`) are discouraged by maintainers due to unverified patches and potential bugs that can misdirect solo-mined blocks.

### What Actually Speeds Up GekkoScience Miners
1. **Latest Official Build:** Run `kanoi/cgminer` v4.13.5 for updated work-delivery timing and full hardware support.
2. **Externally Powered USB Hub:** Never plug sticks directly into standard PC or Raspberry Pi USB ports; use a high-amperage powered hub to prevent brownouts.
3. **Active Cooling:** Keep ASIC temperatures below ~70 °C to prevent thermal throttling and hardware errors.
4. **Incremental Tuning:** Increase frequency in small steps (e.g., 25 MHz) and raise core voltage slightly (e.g., 5 mV) only when hashrate plateaus or drops.

---

## 2. Step-by-Step Guide: Building a DIY Bitaxe Miner

The most practical way to build a working SHA-256 Bitcoin miner at home is assembling an open-source **Bitaxe** (combining a Bitmain ASIC chip, an ESP32 microcontroller, and open-source **AxeOS** firmware).

### Materials & Tools
* **Bitaxe DIY Kit:** Mostly pre-populated PCB, Bitmain SHA-256 ASIC (e.g., BM1368 or BM1370), ESP32 microcontroller, heatsink, cooling fan, and OLED display.
* **Power Supply:** Dedicated 5V 6A external power brick.
* **Tools:** Soldering iron & solder, anti-static mat & wrist strap, thermal paste, magnifier, and multimeter.
* **Bitcoin Wallet:** Address for receiving payouts or solo rewards.

### Assembly & Setup Steps
1. **Static-Safe Workspace:** Use an anti-static mat and grounding wrist strap to protect the ESP32 and ASIC.
2. **Solder Through-Hole Parts:** Solder the remaining through-hole components (headers, connectors, OLED pins) per the open-source Bitaxe schematic.
3. **Inspect & Test Continuity:** Check all solder joints under a magnifier and verify there are no short circuits with a multimeter before applying power.
4. **Install Cooling & Display:** Apply a thin, even layer of thermal paste to the ASIC, seat the heatsink firmly, mount the fan, attach the OLED, and place the board in a stand or case.
5. **Power On & Connect to Wi-Fi:** Plug in the 5V 6A supply. Connect to the temporary ESP32 Wi-Fi access point to open **AxeOS** and enter your home Wi-Fi credentials.
6. **Configure Pool & Wallet:** Open the miner's local IP address in a browser, then enter your Bitcoin wallet address and Stratum pool details (standard pool or solo pool like CKPool).
7. **Verify Performance:** Save, restart, and monitor hashrate, accepted shares, and chip temperatures in AxeOS.

---

## 3. Low-Cost SHA-256 ASIC Chips & Pre-Soldered Kits

### Bare SHA-256 ASIC Chips (Require Hot-Air Rework)
| Chip | Typical Role | Notes |
| :--- | :--- | :--- |
| **BM1387** (~$1.30) | Antminer S9 repair / custom experiments | Cheapest raw SHA-256 ASIC (16nm), but does not fit standard Bitaxe boards. |
| **BM1397** (~$3.50) | Bitaxe Max / Compac F | Cheapest chip with ready-made open-source Bitaxe PCB designs and AxeOS support. Runs hotter than newer chips. |
| **BM1366** | Bitaxe Ultra / Antminer S19 XP | Higher hashrate and lower heat than BM1397 for a few dollars more. |
| **BM1362** | Antminer S19-series maintenance | Low-cost bench chip, but limited DIY community board support. |

### Pre-Soldered Bitaxe Options (No Hot-Air Soldering Required)
* **Bitaxe Gamma (601 / 602 Models — BM1370):** ~1.2 TH/s to 1.5 TH/s at 14W–18W. Best overall balance of efficiency and hashrate.
* **Bitaxe Ultra (BM1366):** ~500 GH/s. Lowest-cost entry point for a complete pre-soldered ASIC unit.
* **ESP32 NerdMiner (~$5):** Purely educational; hashes thousands of times slower than an ASIC.

---

## 4. Custom 4× BM1397 (Compac F–Class) Single-Board Architecture

*Note: The official GekkoScience Compac F schematic is closed-source. This architecture is based on the Bitmain BM1397 datasheet, the open-source Bitaxe Max (`bitaxeorg/bitaxeMax`) KiCad schematics, and the BM1397 UART daisy-chain protocol.*

### Option 1: True 4× BM1397 Single-Board Miner (Parallel Power Topology)
Because four overclocked BM1397 chips can draw **60W–100W**, standard 5V USB cannot power the board. Power is supplied via a **12V DC input** (XT60 or 6-pin PCIe), while a **single USB-C cable** handles host data.

```text
[12V DC Power In] ──┬──► [5V Buck] ───────────────────► 5V PWM Cooling Fans
(6-pin PCIe / XT60) │
                    ├──► [3.3V & 1.8V LDOs] ──────────► Logic & Level Shifters
                    │
                    └──► [4x Sync Buck Regulators] ───► ~1.4V–1.6V Core Rail
                         (e.g., TPS40305 + DS4432U+     (1 regulator per chip,
                          I2C voltage control)           shared common GND)

[Host PC / Pi]
      │ (Single USB-C Data)
      ▼
[USB-to-UART Bridge] (FT230X / FT232RL)
      │ 3.3V UART (TX, RX, RTS)
      ▼
[1.8V Level Shifter] (e.g., SN74AXC4T774) ◄── [25 MHz Crystal Oscillator]
      │                                                    │
      │ CI (TX)   RO (RX)   NRSTI (RTS)                    │ CLKI
      ▼           ▲         ▼                              ▼
 ┌──────────────────────────────────────────────────────────────┐
 │  BM1397 #1  (BI pulled LOW, MODE set for L→R routing)        │
 └──────┬─────────▲─────────┬──────────────────────────────┬────┘
        │ CO→CI   │ RO→RI   │ NRSTO→NRSTI                  │ CLKO→CLKI
        ▼         │         ▼                              ▼
 ┌──────────────────────────────────────────────────────────────┐
 │  BM1397 #2  (BI pulled LOW)                                  │
 └──────┬─────────▲─────────┬──────────────────────────────┬────┘
        │ CO→CI   │ RO→RI   │ NRSTO→NRSTI                  │ CLKO→CLKI
        ▼         │         ▼                              ▼
 ┌──────────────────────────────────────────────────────────────┐
 │  BM1397 #3  (BI pulled LOW)                                  │
 └──────┬─────────▲─────────┬──────────────────────────────┬────┘
        │ CO→CI   │ RO→RI   │ NRSTO→NRSTI                  │ CLKO→CLKI
        ▼         │         ▼                              ▼
 ┌──────────────────────────────────────────────────────────────┐
 │  BM1397 #4  (BI pulled LOW; CO/CLKO/NRSTO left floating)     │
 └──────────────────────────────────────────────────────────────┘
```

#### Key Design Rules
1. **Parallel Core Power:** All four chips share a common ground, each fed ~1.4V–1.6V by its own synchronous buck converter (e.g., **TI TPS40305**). This avoids the complex signal isolation required by series-powered hashboards.
2. **1.8V Logic & Level Shifting:** BM1397 UART operates at **1.8V**. One level shifter (`SN74AXC4T774`) bridges the 3.3V USB-to-UART IC to Chip #1; signals then cascade directly chip-to-chip.
3. **Daisy-Chain Signals:**
   * `CI` / `CO`: Command In/Out (jobs & register writes downstream).
   * `RO` / `RI`: Response Out/In (nonces & status upstream).
   * `CLKI` / `CLKO`: Single **25 MHz** clock propagated down the chain.
   * `NRSTI` / `NRSTO`: Active-low hardware reset (driven by USB bridge `RTS`).
   * `BI`: Busy Input—must be pulled **LOW** on every chip.
   * `MODE`: Configures left-to-right vs. right-to-left pinout for clean trace routing.
4. **Software / Driver Note:** Chips boot at address `0` at 115200 baud (8N1) and are enumerated sequentially. Running on `kanoi/cgminer` requires matching the USB bridge VID/PID and chip count to a multi-chip BM1397 profile—or replacing the USB bridge with an **ESP32-S3** to run **AxeOS** standalone over Wi-Fi.

### Option 2: 4-Stick Compac F Carrier Board (For Existing USB Sticks)
If combining four existing Compac F sticks, design a heavy-duty 4-port powered USB 2.0 hub PCB:
```text
[12V DC In] ──► [High-Current 5V 20A Buck] ──┬──► USB-A Port 1 (Compac F #1)
                                             ├──► USB-A Port 2 (Compac F #2)
                                             ├──► USB-A Port 3 (Compac F #3)
                                             └──► USB-A Port 4 (Compac F #4)
                                                 (Polyfuse + bulk caps per port)

[Host PC / Pi] ──► [USB 2.0 Hub IC] ─────────┴──► D+ / D- routed to all 4 ports
 (1 USB cable)     (e.g., FE1.1s or TI TUSB2046B,
                    with 5V VBUS back-feed blocked)
```

---

## 5. PCB Component Placement & KiCad Layout Notes

### Board Zone Reference
| Board Zone | Reference Designators | Components & Role |
| :--- | :--- | :--- |
| **Top-Left (Power Entry)** | `J1`, `F1`, `D1` | **XT60 / 6-pin PCIe 12V DC Input**, inline blade fuse, TVS surge diode, and bulk input capacitors. |
| **Top Row (Cooling & VRMs)** | `VRM1–VRM4`, `L1–L4`, `FAN1–FAN4` | **4× TI TPS40305 synchronous buck regulators** (~1.4V–1.6V at up to ~12A per chip) and **4× 5V 4-pin PWM fan headers**. |
| **Center Row (Hashing Core)** | `U1–U4` | **4× Bitmain BM1397 ASICs** with 40×40 mm heatsink mounting holes and short, direct 1.8V daisy-chain traces. |
| **Bottom-Left (Host & Logic)** | `J2`, `U5`, `U6`, `X1` | **USB-C data port**, **FT230X** USB-to-UART bridge, **SN74AXC4T774** 1.8V level shifter, **25.000 MHz** crystal, and status LEDs (`PWR`, `TX`, `RX`, `ERR`). |
| **Logic Power & Test Points** | `U11`, `U12`, `TP_*` | **3.3V and 1.8V LDOs** and test pads (`TP_CORE1–4`, `TP_1.8V`, `TP_TX`, `TP_RX`) for bench probing. |

### Critical KiCad Implementation Notes
* **Pre-Regulate the LDOs:** Feed the **3.3V** and **1.8V** LDOs from a **5V buck regulator** (shared with the 5V PWM fans) rather than directly from 12V to prevent LDO overheating.
* **USB-C VBUS Isolation:** Never connect the 12V bus to USB-C `VBUS`. Power the FT230X from USB-C 5V (or its internal 3.3V regulator) and share only `GND` with the host to prevent back-feeding.
* **Voltage Control:** Add a **Maxim DS4432U+** I²C current DAC to each TPS40305 feedback pin for software voltage tuning, or use a precision trimmer potentiometer per VRM for manual adjustment.
* **4-Layer PCB Stackup:** Use **2 oz copper** on outer layers, a solid continuous ground plane on Layer 2, and wide 1.5V core pours between inductors (`L1–L4`) and each BM1397.

---

## Diagrams
*(Tip: Right-click and save the two generated PCB layout and schematic images from the chat into an `images/` folder in your GitHub repository, then link them here.)*
* `images/bm1397_quad_pcb_layout.jpg` — Top-down PCB component placement diagram
* `images/bm1397_quad_schematic.jpg` — Full 4× BM1397 electrical schematic