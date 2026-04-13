# Hardware Assembly Guide

## 📦 Bill of Materials (BOM)

### Electronic Components

| Item | Part Number / Specification | Qty | Source | Est. Price |
|------|----------------------------|-----|--------|------------|
| ESP32 Development Board | ESP32-DevKitC-32E (38-pin) | 1 | Amazon, AliExpress | $8-12 |
| ADS1115 ADC Module | 16-bit I2C ADC, address 0x48 | 1 | Amazon, Adafruit | $8-12 |
| MPXV7002DP Sensor | Differential pressure sensor ±2kPa | 1 | Digi-Key, Mouser | $15-20 |
| Dupont Wires (M-F) | Male-to-Female jumper wires | 3 | Arduino kit | $0.50 |
| Dupont Wires (F-F) | Female-to-Female jumper wires | 4 | Arduino kit | $0.50 |
| USB Power Adapter | 5V 2A Micro-USB | 1 | Any phone charger | $5-10 |

**Subtotal Electronics: ~$35-55**

### HVAC Installation Parts

| Item | Specification | Qty | Source | Est. Price |
|------|--------------|-----|--------|------------|
| PVC Tubing | 1/8" ID × 1/4" OD, 10ft | 1 | USA Sealing ZUSA-HT-116 | $10-15 |
| Brass Fittings | 1/8" NPT male → 1/8" barb | 2 | MAACFLOW (Amazon) | $6-10 |
| HVAC Foil Tape | 2" width aluminum | 1 roll | Home Depot, Lowe's | $8-12 |
| Teflon Tape | 1/2" PTFE thread seal | 1 roll | Hardware store | $2-3 |

**Subtotal HVAC Parts: ~$25-40**

### Enclosure & Assembly

| Item | Specification | Qty | Source | Est. Price |
|------|--------------|-----|--------|------------|
| 3D Printed Enclosure | PETG filament | 1 | Your 3D printer | $5-10 |
| Hot Glue Sticks | Standard size | 5-10 | Hardware store | $2-5 |
| Zip Ties | 4" or 6" small | 10 | Hardware store | $3-5 |

**Subtotal Enclosure: ~$10-20**

### **TOTAL PROJECT COST: $70-115**

*(Lower if you already have common items like USB chargers, hot glue gun, zip ties)*

---

## 🔌 Wiring Diagram

### Complete Wiring Schematic

```
┌─────────────────────────────────────────────────────────────────┐
│                   HVAC FILTER MONITOR WIRING                     │
│                         (7 wires total)                          │
└─────────────────────────────────────────────────────────────────┘

┌──────────────┐        ┌──────────────┐        ┌──────────────┐
│   ESP32      │        │  ADS1115     │        │ MPXV7002DP   │
│  DevKitC     │        │  16-bit ADC  │        │ Diff Press   │
└──────────────┘        └──────────────┘        └──────────────┘

Power Distribution:
─────────────────
ESP32 VIN (5V) ──┬──[F-F]──→ ADS1115 VDD (shared power)
                 │
                 └──[M-F]──→ MPXV Pin 3 (Vcc, 5V)

ESP32 3V3 ─────────[F-F]──→ ADS1115 VDD (logic level)

ESP32 GND ──────┬──[F-F]──→ ADS1115 GND
                │
                └──[M-F]──→ MPXV Pin 2 (GND)

I2C Communication:
──────────────────
ESP32 GPIO21 (SDA) ─[F-F]──→ ADS1115 SDA

ESP32 GPIO22 (SCL) ─[F-F]──→ ADS1115 SCL

Analog Signal:
──────────────
ADS1115 A0 ─────────[M-F]──→ MPXV Pin 1 (Vout)


Wire Count:
───────────
Male-to-Female: 3 wires (MPXV connections)
Female-to-Female: 4 wires (ESP32 ↔ ADS1115)


Pin Definitions:
────────────────
ESP32 DevKitC-32E (38-pin):
┌────┬─────────┬──────────────┐
│ Pin│ Label   │ Function     │
├────┼─────────┼──────────────┤
│ 1  │ 3V3     │ 3.3V output  │
│ 2  │ EN      │ Not used     │
│ 3  │ GPIO36  │ Not used     │
│... │ ...     │ ...          │
│ 13 │ GPIO21  │ I2C SDA      │
│ 14 │ GPIO22  │ I2C SCL      │
│... │ ...     │ ...          │
│ 37 │ VIN     │ 5V input     │
│ 38 │ GND     │ Ground       │
└────┴─────────┴──────────────┘

ADS1115 Module:
┌─────┬──────────┐
│ Pin │ Function │
├─────┼──────────┤
│ VDD │ 3.3-5V   │
│ GND │ Ground   │
│ SCL │ I2C CLK  │
│ SDA │ I2C Data │
│ A0  │ Analog 0 │
│ A1  │ Not used │
│ A2  │ Not used │
│ A3  │ Not used │
└─────┴──────────┘

MPXV7002DP (with cable):
┌─────┬──────────────┬──────┐
│ Pin │ Wire Color   │ Func │
├─────┼──────────────┼──────┤
│ 1   │ Blue/Black   │ Vout │
│ 2   │ Black/Brown  │ GND  │
│ 3   │ Red/Orange   │ Vcc  │
└─────┴──────────────┴──────┘
(Wire colors vary by manufacturer)
```

---

## 🔧 Assembly Instructions

### Step 1: Prepare Components

**Before you begin:**
- [ ] Verify all components received
- [ ] Check ESP32 has male headers soldered
- [ ] Verify ADS1115 has headers (may need soldering)
- [ ] Identify MPXV7002DP pins (check datasheet or label)
- [ ] Test Dupont wire continuity (optional but recommended)

### Step 2: Test Components Individually

**ESP32 Power Test:**
```
1. Connect ESP32 to USB power
2. Blue LED should illuminate
3. Device should appear on computer (COM port)
4. If no LED: Check USB cable (try different one)
```

**ADS1115 Test (optional):**
```
1. Connect ADS1115 VDD to 3.3V
2. Connect ADS1115 GND to ground
3. Measure voltage on VDD pin: should read 3.3V
4. No smoke = good!
```

**MPXV7002DP Test:**
```
1. Apply 5V to Pin 3 (Vcc)
2. Connect Pin 2 to ground
3. Measure Pin 1 (Vout): should read ~2.5V at rest
4. Gently blow on sensor ports: voltage should change
5. Stop blowing: voltage returns to ~2.5V
```

### Step 3: Wire Connections (Inside Enclosure)

**⚠️ DO NOT power on until all connections verified!**

**Connection Order (recommended):**

1. **ESP32 to ADS1115 (I2C + Power):**
   ```
   a. Female-Female wire: ESP32 GPIO21 → ADS1115 SDA
   b. Female-Female wire: ESP32 GPIO22 → ADS1115 SCL
   c. Female-Female wire: ESP32 3V3 → ADS1115 VDD
   d. Female-Female wire: ESP32 GND → ADS1115 GND
   ```

2. **ESP32 to MPXV7002DP (Power):**
   ```
   a. Male-Female wire: ESP32 VIN → MPXV Pin 3 (Vcc, red wire)
   b. Male-Female wire: ESP32 GND → MPXV Pin 2 (GND, black wire)
   
   Note: Use DIFFERENT GND pin on ESP32 if available, or share
   ```

3. **ADS1115 to MPXV7002DP (Signal):**
   ```
   a. Male-Female wire: ADS1115 A0 → MPXV Pin 1 (Vout, blue wire)
   ```

**Connection Checklist:**
- [ ] 7 wires total connected
- [ ] No bare wire exposed (except at pins)
- [ ] All Dupont connectors fully seated
- [ ] No shorts between adjacent pins
- [ ] MPXV Pin 3 connected to ESP32 VIN (5V) ← Critical!
- [ ] MPXV Pin 2 connected to ESP32 GND
- [ ] MPXV Pin 1 connected to ADS1115 A0

### Step 4: Hot Glue Strain Relief

**Why:** Vibration from HVAC blower can loosen Dupont connections over time.

**Procedure:**
```
1. Heat hot glue gun to operating temperature
2. Apply SMALL dot of glue at each Dupont connection
3. Cover only the plastic housing, NOT the metal pins
4. Let cool for 2-3 minutes before handling
5. Test: Gently tug each wire - should not pull out
6. If connection pulls out: Remove glue, reconnect, reapply
```

**Hot Glue Locations (7 spots):**
- [ ] ESP32 GPIO21 (SDA)
- [ ] ESP32 GPIO22 (SCL)
- [ ] ESP32 3V3
- [ ] ESP32 GND (to ADS1115)
- [ ] ESP32 VIN (to MPXV)
- [ ] ESP32 GND (to MPXV)
- [ ] ADS1115 A0 (to MPXV)

**⚠️ Warnings:**
- Don't use too much glue (makes removal difficult)
- Don't glue metal pins (prevents troubleshooting)
- Let glue cool completely before moving assembly
- Keep glue away from sensor ports on MPXV

### Step 5: Component Mounting in Enclosure

**Layout (recommended):**
```
┌─────────────────────────────────────┐
│  3D Printed Enclosure (Top View)    │
│                                     │
│  ┌────────┐     ┌─────────┐        │
│  │ ESP32  │     │ADS1115  │        │
│  │        │     │         │        │
│  └────────┘     └─────────┘        │
│                                     │
│                    ┌──────────┐    │ ← Tube exit holes
│  USB port ────────→│ MPXV7002 │────┼──→ (near holes)
│  access here       │ Sensor   │    │
│                    └──────────┘    │
│                                     │
└─────────────────────────────────────┘

Position MPXV close to tube exit holes!
```

**Mounting Methods:**

**Option A: Hot Glue (permanent, simple):**
```
1. Place component in desired position
2. Apply hot glue dots on corners (not center)
3. Press down gently until glue sets
4. Avoid gluing over screw holes or mounting tabs
```

**Option B: Standoffs (removable, professional):**
```
1. Use M2.5 or M3 standoffs (4-6mm height)
2. Hot glue standoffs to enclosure floor
3. Use screws or zip-ties to secure boards to standoffs
4. Allows easy removal for troubleshooting
```

**Option C: Velcro Tape (removable, quick):**
```
1. Apply small velcro squares to component bottom
2. Apply mating velcro to enclosure floor
3. Press components in place
4. Easy to remove/reposition
```

**Recommended: Hot glue for ESP32/ADS1115, standoffs for MPXV**

### Step 6: Tubing Connection

**MPXV7002DP has two pressure ports:**
```
┌─────────────────────┐
│   MPXV7002DP        │
│                     │
│   Port 1 (P+) ○────┼──→ Connect to P2 (HIGH pressure tap)
│                     │     After filter / Supply side
│                     │
│   Port 2 (P-) ○────┼──→ Connect to P1 (LOW pressure tap)
│                     │     Before filter / Return side
│                     │
└─────────────────────┘

Nipple size: 3mm OD
Tubing: 1/8" ID (3.175mm) = snug fit!
```

**Connection Procedure:**
```
1. Cut two lengths of tubing:
   - P1 tube: Measure HVAC → enclosure + 6" slack
   - P2 tube: Measure HVAC → enclosure + 6" slack

2. Thread tubes through enclosure holes BEFORE connecting to MPXV
   (Can't thread after connection - tubes won't flex that much!)

3. Push tube onto MPXV Port 2 (reference/low pressure):
   - Insert tube straight onto nipple
   - Push firmly until bottomed out (~1cm insertion)
   - Tube should grip nipple snugly
   - Label this tube "P1 - RETURN" with tape

4. Push tube onto MPXV Port 1 (positive/high pressure):
   - Same procedure
   - Label this tube "P2 - SUPPLY" with tape

5. Verify labels:
   - Port 1 → P2 tube (HIGH, after filter) ✓
   - Port 2 → P1 tube (LOW, before filter) ✓
   - CRITICAL: Wrong connection = negative readings!
```

### Step 7: Enclosure Final Assembly

**Checklist before closing lid:**
- [ ] All 7 electrical connections secure with hot glue
- [ ] ESP32, ADS1115, MPXV mounted firmly
- [ ] Tubes threaded through holes
- [ ] Tubes connected to correct MPXV ports (labeled!)
- [ ] USB port accessible through cutout
- [ ] No loose wires touching each other
- [ ] No components blocking lid closure
- [ ] Ventilation holes not blocked (MPXV needs airflow!)

**Close Enclosure:**
```
1. Route wires neatly (avoid pinching)
2. Align lid with base
3. Snap/screw lid closed (depends on design)
4. Verify lid is fully seated
5. Tubes should exit cleanly through holes
```

### Step 8: Pre-Installation Testing

**Before installing on HVAC, test on workbench:**

**Power-On Test:**
```
1. Connect ESP32 to USB power
2. Blue LED should illuminate
3. Device should boot (check serial log if possible)
4. Wait 30 seconds for WiFi connection
5. Check Home Assistant - device should appear
```

**Sensor Reading Test:**
```
1. With power on, check Home Assistant:
   - Pressure Voltage: should read ~2.5V (±0.2V)
   - Pressure Drop: should read ~0.00 inWC (near zero)

2. Blow test:
   - Gently blow into one tube (not both!)
   - Pressure should increase (positive reading)
   - Stop blowing - returns to ~0.00 inWC
   
3. Suck test:
   - Gently suck on one tube
   - Pressure should show ~0.00 (sensor clamps to zero)
   - Stop - returns to ~0.00 inWC
```

**If readings are wrong:**
- Voltage stuck at 0V: Check MPXV power (Pin 3 = 5V, Pin 2 = GND)
- Voltage stuck at 5V: Check MPXV signal wire (Pin 1 → ADS1115 A0)
- Voltage ~2.5V but pressure wrong: Check calibration formula in YAML
- Negative pressure: Tubes swapped! Reconnect correctly.

---

## 🔌 Power Options

### Option 1: USB Wall Adapter (Recommended)

**Advantages:**
- ✓ Simple, reliable
- ✓ Uses existing phone charger
- ✓ Easy to troubleshoot
- ✓ No battery maintenance

**Requirements:**
- 5V output, 500mA minimum (2A recommended)
- Micro-USB cable
- Wall outlet near HVAC (or extension cord)

**Connection:**
```
Wall Outlet → USB Adapter → Micro-USB Cable → ESP32
```

### Option 2: Power from HVAC 24VAC Transformer

**⚠️ NOT RECOMMENDED for beginners - requires additional components!**

**Would require:**
- 24VAC → 5VDC step-down converter
- Isolation circuitry
- Proper wire gauge for safety

**Skip this unless you're an electrical engineer.**

### Option 3: Battery Power

**⚠️ NOT RECOMMENDED - HVAC already requires power!**

When power is out, HVAC can't run, so filter monitoring is useless. Battery adds complexity with no benefit.

---

## 🎨 Enclosure Design Notes

### 3D Print Settings

```
Material: PETG (recommended)
- Heat resistant (HVAC room can get warm)
- WiFi transparent (better signal)
- Durable, impact resistant

Alternative: PLA (acceptable)
- Easier to print
- WiFi slightly degraded
- May warp in hot HVAC room

Print Settings:
- Layer height: 0.2mm
- Infill: 20%
- Wall thickness: 3-4 perimeters
- Supports: Only if needed for overhangs
- Print time: ~2-4 hours (depending on size)
```

### Critical Enclosure Features

**Must have:**
- [ ] 2× tube holes (7-8mm diameter each, or single 12×8mm slot)
- [ ] USB port access cutout (10mm × 8mm)
- [ ] Ventilation slots (10-15 slots, 1mm × 10mm each)
- [ ] Mounting holes or bracket attachment points
- [ ] Internal clearance: 100mm × 55mm × 40mm minimum

**Nice to have:**
- Status LED window (to see ESP32 LED)
- Cable management clips
- Snap-fit lid (no screws needed)
- Modular design (easy disassembly)

### Mounting Options

**Option A: Wall-mounted bracket (included in design):**
```
- 2-arm claw design
- Screws to wall
- Box slides in/out for maintenance
```

**Option B: Direct HVAC mount:**
```
- Use zip-ties through mounting holes
- Attach to air handler side panel
- Very short tube runs
```

**Option C: Shelf mount:**
```
- Place on nearby shelf
- No drilling required
- Longer tube runs
```

---

## ✅ Final Assembly Checklist

### Electronics Assembly
- [ ] ESP32 tested and working
- [ ] ADS1115 module headers soldered (if needed)
- [ ] MPXV7002DP pins identified
- [ ] All 7 wires connected correctly
- [ ] Hot glue applied to all connections
- [ ] Components mounted in enclosure
- [ ] Tubes connected to MPXV (labeled P1/P2)
- [ ] Enclosure lid closed
- [ ] Power-on test passed
- [ ] Sensor readings verified

### Ready for HVAC Installation
- [ ] Tubing length measured and cut
- [ ] Brass fittings purchased
- [ ] HVAC foil tape purchased
- [ ] Teflon tape purchased
- [ ] Drill and 3/16" bit ready
- [ ] Installation location marked on HVAC
- [ ] All tools gathered

**Proceed to HVAC installation when all items checked!** ✓

---

## 📸 Assembly Photos

*(Add your assembly photos here for documentation)*

---

## 🔧 Troubleshooting

See main [Troubleshooting Guide](../docs/troubleshooting.md) for detailed diagnostics.

**Quick fixes:**
- No power: Check USB cable and adapter
- No WiFi: Check credentials in secrets.yaml
- Wrong readings: Verify wiring, check tube connections
- Intermittent connection: Re-hot-glue Dupont wires

---

**Questions? Open an issue on GitHub!**
