# HVAC Installation Guide

## ⚠️ SAFETY FIRST

**BEFORE YOU BEGIN:**

```
🔴 TURN OFF HVAC AT BREAKER - ELECTRICAL SHOCK HAZARD!
🔴 Verify power is OFF with voltage tester
🔴 Wait 5 minutes for capacitors to discharge
🔴 Lock out breaker if possible (LOTO procedure)
🔴 Keep children and pets away from work area
```

**This guide assumes you are comfortable with:**
- Using power tools safely
- Drilling into sheet metal
- Basic HVAC system knowledge
- Working around electrical equipment (powered OFF)

**If unsure: Hire a licensed HVAC technician!**

---

## 📋 Table of Contents

- [Overview](#overview)
- [Pressure Tap Theory](#pressure-tap-theory)
- [Supported HVAC Configurations](#supported-hvac-configurations)
  - [Upflow Units](#upflow-units)
  - [Downflow Units](#downflow-units)
  - [Horizontal Units](#horizontal-units)
- [Specific Installation: Ameristar M4AH4025A1000AA](#specific-installation-ameristar-m4ah4025a1000aa)
- [Installation Procedure](#installation-procedure)
- [Testing and Calibration](#testing-and-calibration)
- [Troubleshooting](#troubleshooting)

---

## 🎯 Overview

This guide covers installation of pressure taps on your HVAC air handler to measure differential pressure across the filter. The key principle:

**P1 (LOW) before filter, P2 (HIGH) after filter = Filter-only differential pressure**

---

## 📚 Pressure Tap Theory

### Why Two Taps?

```
Air Flow →  [P1 LOW]  →  FILTER  →  [P2 HIGH]  →  Blower
            (Before)               (After)

Differential Pressure = P2 - P1
- Clean filter: Small difference (0.08-0.15 inWC)
- Dirty filter: Large difference (0.40-0.60 inWC)
- Clogged filter: Very large (>1.0 inWC)
```

### What NOT to Measure

**❌ WRONG: Measuring entire system**
```
Air Flow →  [P1]  →  Filter → Coil → Blower → [P2]
            (Before filter)         (After everything)

Problem: Pressure includes filter + coil + blower
- Can't isolate filter condition
- Too many confounding variables
- Unreliable filter alerts
```

**✓ CORRECT: Measuring filter only**
```
Air Flow →  [P1]  →  FILTER  →  [P2]  →  Coil → Blower
            (Before)         (After)

Benefit: Pressure only reflects filter
- Clear, unambiguous reading
- Direct filter condition
- Reliable alerts
```

---

## 🏠 Supported HVAC Configurations

### Upflow Units

**Air enters bottom, exits top (most common residential)**

```
     ┌─────────────────┐
     │   SUPPLY AIR    │ ← To house
     │   (Ductwork)    │
     └────────┬────────┘
              │
     ┌────────▼────────┐
     │                 │
     │  [P2 HIGH] ←───┼── Drill here (after filter, supply plenum)
     │                 │
     │  ▓▓ COIL ▓▓     │ ← Evaporator coil
     │                 │
     │  ═══ FILTER ═══ │ ← Filter slot
     │                 │
     │  [P1 LOW] ←────┼── Drill here (before filter, return plenum)
     │                 │
     └────────▲────────┘
              │
     ┌────────┴────────┐
     │   RETURN AIR    │ ← From house
     │   (Ductwork)    │
     └─────────────────┘

Tap Placement (Upflow):
- P1: Lower section, 2-4" from bottom (before filter)
- P2: Upper section, 8-12" from bottom (after filter, before coil)
- Vertical separation: 4-8 inches typical
```

### Downflow Units

**Air enters top, exits bottom (less common, attics/closets)**

```
     ┌─────────────────┐
     │   RETURN AIR    │ ← From house
     │   (Ductwork)    │
     └────────┬────────┘
              │
     ┌────────▼────────┐
     │                 │
     │  [P1 LOW] ←────┼── Drill here (before filter, return plenum)
     │                 │
     │  ═══ FILTER ═══ │ ← Filter slot (top section)
     │                 │
     │  [P2 HIGH] ←───┼── Drill here (after filter, before coil)
     │                 │
     │  ▓▓ COIL ▓▓     │ ← Evaporator coil
     │                 │
     └────────▲────────┘
              │
     ┌────────┴────────┐
     │   SUPPLY AIR    │ ← To house
     │   (Ductwork)    │
     └─────────────────┘

Tap Placement (Downflow):
- P1: Upper section, near top (before filter)
- P2: Lower section, below filter (after filter, before coil)
- Vertical separation: 4-8 inches typical
```

### Horizontal Units

**Air flows horizontally (crawl spaces, attics)**

```
     RETURN AIR                           SUPPLY AIR
     (From house)                         (To house)
          │                                    │
          ▼                                    ▼
     ┌────────┬───────────┬──────────┬────────────┐
     │        │           │          │            │
     │  [P1]  │  FILTER   │  [P2]    │  COIL      │
     │  LOW   │           │  HIGH    │            │
     │        │           │          │            │
     └────────┴───────────┴──────────┴────────────┘

Tap Placement (Horizontal):
- P1: Upstream side, before filter (left in diagram)
- P2: Downstream side, after filter (right in diagram)
- Horizontal separation: Depends on unit size
```

---

## 🔧 Specific Installation: Ameristar M4AH4025A1000AA

### Unit Specifications

```
Model: Ameristar M4AH4025A1000AA
Capacity: 2.5 Ton (24,000 BTU)
Configuration: Multi-position (factory upflow)
Dimensions: 41-3/8"H × 18-1/8"W × 20-1/2"D
Filter Size: 18" × 20" × 1"
Refrigerant: R-410A

Air Flow (Upflow):
- Air enters from BOTTOM (return duct)
- Passes through FILTER (lower section, ~6-10" from floor)
- Passes through EVAPORATOR COIL (middle section)
- Exits from TOP (supply duct)
```

### Exact Tap Locations (Upflow Configuration)

**Based on actual installation photos and filter position:**

```
┌─────────────────────────────────────┐
│  TOP - Supply Duct Connection       │ ← ~42" from floor
│  (To house ductwork)                │
├─────────────────────────────────────┤
│                                     │
│  ▓▓▓▓▓ Evaporator Coil ▓▓▓▓▓       │ ← Middle section
│  ▓▓▓▓▓ (A-Coil) ▓▓▓▓▓              │   (~12-36" from floor)
│                                     │
├─────────────────────────────────────┤
│  [GRAY CABINET BOTTOM]              │ ← Visible transition
│                                     │
│  ⬅ [P2 HIGH] DRILL HERE            │ ← 8-10" from floor ✓
│     LEFT side panel                 │   (After filter)
│                                     │   (Supply plenum)
├─────────────────────────────────────┤
│  ╔═══════════════════════════════╗  │
│  ║  FILTER SLOT (18×20×1)       ║  │ ← Filter visible here
│  ║  Filtrete brand              ║  │   (~6-10" from floor)
│  ╚═══════════════════════════════╝  │
├─────────────────────────────────────┤
│  ⬅ [P1 LOW] DRILL HERE             │ ← 2-4" from floor ✓
│     LEFT side panel                 │   (Before filter)
│                                     │   (Return plenum)
│  [Metal return plenum]              │
└─────────────────────────────────────┘
     ↑                             ↑
  Floor                    Refrigerant lines
                          (RIGHT side - avoid!)

MEASUREMENTS FROM FLOOR:
- P1 (LOW): 3 inches from floor
- P2 (HIGH): 9 inches from floor
- Spacing: 6 inches vertical separation
- Side: LEFT panel (flat metal, away from copper lines)
```

### Pre-Installation Photos

**Take these photos BEFORE drilling (documentation):**

1. **Overall unit view** (like you provided)
2. **Filter slot with filter removed** (shows internal layout)
3. **LEFT side panel** (where you'll drill)
4. **Tape marks** showing P1 and P2 locations
5. **Inside view** (flashlight through filter slot)

### Tools and Materials Checklist

**Tools:**
- [ ] Cordless drill
- [ ] 3/16" (4.76mm) drill bit
- [ ] File or deburring tool
- [ ] Adjustable wrench or pliers
- [ ] Tape measure
- [ ] Marker or pencil
- [ ] Flashlight
- [ ] Safety glasses
- [ ] Work gloves

**Materials:**
- [ ] 2× Brass barbed fittings (1/8" NPT male → 1/8" hose barb)
- [ ] 10 ft tubing (1/8" ID × 1/4" OD PVC, USA Sealing ZUSA-HT-116)
- [ ] HVAC aluminum foil tape (2" width)
- [ ] Teflon tape (PTFE thread seal)
- [ ] Small zip-ties (cable management)
- [ ] Masking tape (marking drill points)
- [ ] Scissors (cutting tubing)

---

## 🔨 Installation Procedure

### Step 1: Power OFF and Preparation

```
1. Turn OFF HVAC at breaker ⚡ CRITICAL!
2. Verify power OFF with non-contact voltage tester
3. Wait 5 minutes for capacitors to discharge
4. Remove thermostat batteries (prevents accidental start)
5. Place "DO NOT TURN ON" sign at breaker
6. Gather all tools and materials
7. Clear work area around air handler
```

### Step 2: Locate Filter Position

```
1. Remove filter access panel (front of unit)
   - Usually has 1-2 screws or snap clips
   - Slide panel down/out

2. Remove filter
   - Slide filter out completely
   - Note filter size (verify 18×20×1 for Ameristar)
   - Note airflow direction arrow on filter frame

3. Inspect internally
   - Shine flashlight into filter opening
   - Locate evaporator coil (above filter slot)
   - Locate return plenum (below filter slot)
   - Identify clear areas for pressure taps
   - Take photo for reference
```

### Step 3: Mark Tap Locations

**Critical measurements for Ameristar M4AH4025A1000AA:**

```
P1 (LOW PRESSURE) - Before Filter:
1. Measure 3 inches UP from floor
2. Mark on LEFT side panel
3. Horizontal position: ~9 inches from front edge (centered)
4. Use masking tape to mark "P1 LOW"
5. Double-check: Mark is BELOW filter slot opening ✓

P2 (HIGH PRESSURE) - After Filter:
1. Measure 9 inches UP from floor
2. Mark on LEFT side panel
3. Align horizontally with P1 (same distance from front)
4. Use masking tape to mark "P2 HIGH"
5. Double-check: Mark is ABOVE filter slot opening ✓

Verification:
- P1 at 3" → Below filter ✓
- P2 at 9" → Above filter ✓
- Spacing: 6 inches apart ✓
- Side: LEFT panel (not RIGHT with copper lines) ✓
```

### Step 4: Verify from Inside

**CRITICAL: Check for internal obstructions before drilling!**

```
1. Reach inside through filter opening
2. Shine flashlight on internal side of marked spots
3. Feel behind P1 mark (3" height):
   - Should be open return plenum ✓
   - No ducts, wires, or brackets ✗
   - Adjust mark if obstruction found

4. Feel behind P2 mark (9" height):
   - Should be open space after filter ✓
   - Below evaporator coil ✓
   - No coil tubes or drain pan ✗
   - Adjust mark if obstruction found

5. Take photo of internal view
6. Confirm both marks are clear for drilling
```

### Step 5: Drill Pressure Tap Holes

**⚠️ SAFETY: Wear safety glasses! Metal shavings can cause injury!**

```
1. Verify power still OFF at breaker

2. Drill P1 hole (lower, 3" from floor):
   a. Center drill bit on P1 mark
   b. Start drill slowly (prevent walking)
   c. Drill straight through sheet metal (perpendicular)
   d. Maintain steady pressure (don't force)
   e. Drill completely through (feel breakthrough)
   f. Hole size: 3/16" (4.76mm) diameter

3. Drill P2 hole (upper, 9" from floor):
   a. Same procedure as P1
   b. Keep drill perpendicular
   c. Clean hole all the way through

4. Deburr both holes:
   a. Use file on OUTSIDE edges (smooth sharp edges)
   b. Use file on INSIDE edges (reach through filter opening)
   c. Remove all metal shavings with rag
   d. Run finger around holes - should be smooth ✓

5. Vacuum metal shavings:
   a. Use shop vac inside and outside
   b. Clean filter cavity thoroughly
   c. Don't leave shavings in unit (corrosion risk)
```

### Step 6: Install Brass Fittings

```
1. Prepare fittings:
   a. Check threads are clean and undamaged
   b. Apply Teflon tape to NPT threads
   c. Wrap 2-3 times CLOCKWISE (thread direction)
   d. Smooth tape with finger
   e. Tape should not extend past thread end

2. Install P1 fitting (lower hole):
   a. Start threading by hand (finger tight)
   b. Thread should catch easily (if not, check for burrs)
   c. Turn clockwise until hand-tight
   d. Use wrench to tighten 1-2 additional turns
   e. Stop when snug (don't over-torque - can crack metal!)
   f. Fitting should be firm and not rotate

3. Install P2 fitting (upper hole):
   a. Same procedure as P1
   b. Tighten until snug
   c. Both fittings should point same direction (for aesthetics)

4. Check installation:
   - Fittings don't wobble ✓
   - Threads fully engaged ✓
   - Not over-tightened (metal not cracked) ✓
```

### Step 7: Seal with HVAC Foil Tape

**Purpose: Create airtight seal around fittings**

```
1. Clean surface around fittings:
   - Wipe with alcohol or degreaser
   - Remove dust, oil, fingerprints
   - Dry completely

2. Apply foil tape to P1 fitting:
   a. Cut 4-inch square of HVAC foil tape
   b. Center fitting in square
   c. Press tape firmly around fitting base
   d. Smooth outward from center (no wrinkles)
   e. Ensure tape adheres to metal all around
   f. Press hard on edges (good seal)

3. Apply foil tape to P2 fitting:
   a. Same procedure as P1
   b. Press firmly all around

4. Verify seal:
   - No gaps between tape and metal ✓
   - Tape smooth (no bubbles or wrinkles) ✓
   - Fitting completely sealed ✓
```

### Step 8: Connect Tubing

**CRITICAL: Correct tube connections are essential!**

```
1. Cut tubing to length:
   a. Measure distance: P1 fitting → sensor box
   b. Add 12 inches slack (for routing and service)
   c. Cut straight with scissors
   d. Repeat for P2 tube

2. Label tubes (BEFORE connecting):
   a. P1 tube: Wrap masking tape, write "P1 - RETURN"
   b. P2 tube: Wrap masking tape, write "P2 - SUPPLY"
   c. This prevents confusion during final hookup

3. Connect P1 tube (BEFORE filter):
   a. Push 1/8" ID tube onto P1 barbed fitting
   b. Twist slightly while pushing (helps seat)
   c. Push until tube bottoms out on fitting (~1cm)
   d. Tube should grip barbs firmly (no clamp needed)
   e. Tug gently - should not pull off ✓

4. Connect P2 tube (AFTER filter):
   a. Same procedure as P1
   b. Push onto P2 barbed fitting
   c. Verify secure connection

5. Route tubes to sensor box:
   a. Keep tubes together (zip-tie bundle every 12")
   b. Avoid sharp bends (>2" radius minimum)
   c. Keep away from hot surfaces (heat exchanger)
   d. Secure to ductwork or air handler with zip-ties
   e. Leave slack at connections (no tension)
```

### Step 9: Connect to MPXV Sensor

**CRITICAL: Tubes must connect to correct ports!**

```
MPXV7002DP has two pressure ports:

Port 1 (P+, Positive) = HIGH pressure input
Port 2 (P-, Reference) = LOW pressure input

Correct connections:
┌────────────────────────────────────────┐
│  P1 fitting (before filter, RETURN)    │
│  → "P1 - RETURN" labeled tube          │
│  → MPXV Port 2 (P-, Reference)         │ ✓
└────────────────────────────────────────┘

┌────────────────────────────────────────┐
│  P2 fitting (after filter, SUPPLY)     │
│  → "P2 - SUPPLY" labeled tube          │
│  → MPXV Port 1 (P+, Positive)          │ ✓
└────────────────────────────────────────┘

Connection procedure:
1. Identify MPXV ports (check datasheet or markings)
2. Push "P1 - RETURN" tube onto MPXV Port 2
3. Push "P2 - SUPPLY" tube onto MPXV Port 1
4. Verify connections (see labels)
5. Tug gently on each tube (should not pull off)

⚠️ IF TUBES REVERSED:
   Symptom: Negative pressure readings when HVAC runs
   Fix: Swap tubes at MPXV sensor
```

### Step 10: Mount Sensor Box

**Choose mounting location:**

```
Option A: Wall-mount near air handler
- Use 3D printed bracket
- Screw bracket to wall
- Slide sensor box into bracket
- Tube length: 2-4 feet typical

Option B: Mount directly on air handler
- Use zip-ties through bracket holes
- Attach to LEFT side panel (near taps)
- Very short tube runs (12-18 inches)
- Professional appearance

Option C: Shelf or platform
- Place on nearby shelf
- No drilling required
- Longer tube runs (may need 6+ feet)
```

### Step 11: Reinstall Filter

```
1. Inspect filter slot:
   - No metal shavings remaining ✓
   - Filter rails clean ✓
   - No obstructions ✓

2. Slide filter back into slot:
   - Airflow arrow pointing correct direction
   - Filter seated fully in rails
   - Filter doesn't block pressure tubes ✓

3. Replace filter access panel:
   - Secure with screws or clips
   - Panel flush against unit

4. Verify filter installation:
   - Pull on filter - should be snug ✓
   - No air gaps around filter edges ✓
```

### Step 12: Power Restoration and Leak Test

```
1. Connect sensor box to USB power

2. Restore HVAC power:
   - Remove "DO NOT TURN ON" sign
   - Turn ON breaker
   - Replace thermostat batteries

3. Test for air leaks:
   a. Set thermostat to run HVAC (cooling or heating)
   b. Wait for blower to start (create pressure)
   c. Listen at pressure tap fittings (P1 and P2)
   d. Should NOT hear hissing air ✓
   e. Run hand around foil tape (feel for air leaks)
   f. If leak detected:
      - Turn OFF HVAC
      - Re-seal with additional foil tape
      - Tighten fitting if needed (don't over-torque)

4. Check sensor readings in Home Assistant:
   - Pressure should be POSITIVE (0.08-0.20 inWC typical)
   - If NEGATIVE: Tubes are reversed! Swap at sensor.
   - If ZERO: Check for leaks or blockages
```

---

## 🧪 Testing and Calibration

### Initial Baseline Measurement

**Requirements:**
- Brand NEW, CLEAN filter installed
- HVAC running in heating or cooling mode
- System running for 10+ minutes (stable airflow)

**Procedure:**

```
1. Install fresh filter (just purchased, never used)

2. Run HVAC for 10 minutes:
   - Set thermostat to heat or cool
   - Let blower reach steady operation
   - Airflow should be constant

3. Check Home Assistant dashboard:
   - Open "Filter Pressure Drop" sensor
   - Note current reading (e.g., 0.12 inWC)
   - This is your BASELINE pressure

4. Update ESPHome configuration:
   a. Edit esphome-hvac-filter.yaml
   b. Find: clean_filter_pressure: "0.12"
   c. Update with your measured value
   d. Calculate threshold: baseline × 4
   e. Update: dirty_filter_threshold: "0.48"
   f. Save file

5. Re-flash ESP32:
   esphome run esphome-hvac-filter.yaml

6. Verify in Home Assistant:
   - Filter Status should show "Clean"
   - Filter Cleanliness should show 0-10%
```

**Typical baseline values:**
- Residential 1" filter: 0.08-0.15 inWC
- Residential 2" filter: 0.05-0.10 inWC  
- Residential 4" filter: 0.03-0.06 inWC
- High-efficiency MERV 13+: 0.15-0.25 inWC

**If your baseline is outside these ranges:**
- Too high (>0.30): Check for leaks, verify filter installed
- Too low (<0.05): Check tube connections, verify HVAC running

### Leak Testing

**Soapy water method:**

```
1. Mix dish soap and water (1:10 ratio)
2. Apply to pressure tap fittings with brush
3. Run HVAC to create pressure
4. Watch for bubbles forming
5. Bubbles = leak! Re-seal with foil tape
6. No bubbles = good seal ✓
```

### Functional Testing

**Verify system responds to filter changes:**

```
Test 1: Clean filter baseline
- Install new filter
- Record pressure (should be low, ~0.12 inWC)

Test 2: Restricted airflow simulation
- Turn OFF HVAC
- Cover 50% of filter with cardboard
- Turn ON HVAC
- Pressure should increase significantly (2-3× baseline)
- Remove cardboard
- Pressure returns to baseline ✓

Test 3: Dirty filter (long-term)
- Run system for weeks/months
- Watch pressure gradually increase
- When threshold exceeded, alert fires ✓
```

---

## 🔧 Troubleshooting

### No Pressure Reading (Always Zero)

**Possible causes:**
- Tubes not connected
- Air leak at fittings
- Sensor not powered
- Wiring error

**Diagnostics:**
```
1. Check Home Assistant - is device online?
2. Check "Pressure Voltage" sensor:
   - Should read ~2.5V at rest
   - If 0V: Power problem (check MPXV Pin 3 = 5V)
   - If 5V: Signal problem (check MPXV Pin 1 connection)
3. Blow test: Gently blow into tube, pressure should change
4. Check tube connections at fittings (pushed on fully?)
5. Check foil tape seal (any gaps?)
```

### Negative Pressure Reading

**Cause:** Tubes connected backwards

**Fix:**
```
1. Turn OFF HVAC
2. At sensor box, swap tubes on MPXV:
   - Remove tube from Port 1
   - Remove tube from Port 2
   - Connect Port 2 tube to Port 1
   - Connect Port 1 tube to Port 2
3. Re-label tubes correctly
4. Turn ON HVAC
5. Pressure should now be positive ✓
```

### Pressure Too High (>1.0 inWC)

**Possible causes:**
- Tube kinked or blocked
- Filter installed backwards
- Filter much higher MERV than expected

**Diagnostics:**
```
1. Check tubes for kinks (unkink if found)
2. Remove filter, check for blockage
3. Verify filter installed with arrow pointing correct direction
4. Check filter MERV rating (MERV 16 has higher pressure drop)
5. If very high MERV (13+), this may be normal - adjust threshold
```

### Erratic/Noisy Readings

**Possible causes:**
- Loose Dupont connections
- EMI from blower motor
- Damaged sensor

**Fixes:**
```
1. Re-hot-glue all Dupont connections
2. Move sensor box away from blower motor
3. Increase filtering in YAML (window_size: 5)
4. Check for damaged tubing (pinched, cracked)
```

### Leak at Pressure Tap Fitting

**Symptoms:**
- Hissing sound when HVAC runs
- Pressure reading lower than expected
- Feel air escaping near fitting

**Fix:**
```
1. Turn OFF HVAC
2. Remove foil tape around leaking fitting
3. Check fitting tightness (tighten 1/4 turn if needed)
4. Re-apply foil tape (press firmly)
5. Apply second layer of foil tape over first
6. Turn ON HVAC, retest
```

---

## 📚 Additional Resources

- [Hardware Assembly Guide](hardware-assembly.md)
- [ESPHome Configuration](esphome-configuration.md)
- [Home Assistant Setup](home-assistant-setup.md)
- [Troubleshooting Guide](troubleshooting.md)

---

## ✅ Installation Checklist

### Pre-Installation
- [ ] All parts and tools gathered
- [ ] HVAC model identified
- [ ] Configuration verified (upflow/downflow/horizontal)
- [ ] Tap locations marked and verified
- [ ] Power OFF at breaker

### Installation
- [ ] Holes drilled and deburred
- [ ] Fittings installed with Teflon tape
- [ ] Fittings sealed with foil tape
- [ ] Tubes cut to length and labeled
- [ ] P1 tube connected (before filter, MPXV Port 2)
- [ ] P2 tube connected (after filter, MPXV Port 1)
- [ ] Sensor box mounted
- [ ] Filter reinstalled
- [ ] Power restored

### Testing
- [ ] No air leaks detected
- [ ] Pressure reading positive (not negative)
- [ ] Baseline measured with clean filter
- [ ] YAML configuration updated
- [ ] ESP32 re-flashed with new baseline
- [ ] Home Assistant dashboard working
- [ ] Filter status shows "Clean"

### Documentation
- [ ] Installation photos taken
- [ ] Baseline value recorded
- [ ] Date of installation noted
- [ ] Filter brand/model documented

**Installation Complete!** 🎉

---

**Questions? Issues? Open a GitHub issue with photos and details!**
