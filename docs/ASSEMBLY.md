# Hardware Assembly Guide

Complete step-by-step guide for assembling the HVAC Filter Monitor electronics.

## 📋 Table of Contents

- [Prerequisites](#prerequisites)
- [Component Overview](#component-overview)
- [Wiring Diagram](#wiring-diagram)
- [Step-by-Step Assembly](#step-by-step-assembly)
- [Testing](#testing)
- [Enclosure Assembly](#enclosure-assembly)
- [Troubleshooting](#troubleshooting)

---

## 🔧 Prerequisites

### Required Components
- ✅ ESP32 DevKit V4 (38-pin, male headers)
- ✅ ADS1115 16-bit ADC module (I2C, address 0x48)
- ✅ MPXV7002DP differential pressure sensor (with cable)
- ✅ 7× Dupont wires (3× Male-to-Female, 4× Female-to-Female)
- ✅ USB 5V 2A wall adapter + Micro-USB cable
- ✅ 3D printed enclosure (PETG recommended)

### Tools Needed
- Hot glue gun + glue sticks
- Wire strippers (if modifying cables)
- Multimeter (for testing)
- Small zip-ties (cable management)
- Tweezers (helpful for small connections)

### Safety
- ⚡ Work on a static-free surface (ESD mat recommended)
- 🔌 Never connect/disconnect while powered on
- 🧤 Let hot glue cool before touching

---

## 📦 Component Overview

### ESP32 DevKit V4
```
Pin Layout (38-pin version):
┌─────────────────────────────┐
│ 3V3  EN  VP   VN  D34  D35  │ ← Left side
│ ...                     ... │
│ VIN GND D13 D12 D14 D27 D26 │
└─────────────────────────────┘
          ↑
      USB Port
      
Key Pins Used:
- VIN (5V) → Power for MPXV
- 3V3 → Power for ADS1115
- GND → Common ground
- GPIO21 (SDA) → I2C data
- GPIO22 (SCL) → I2C clock
```

### ADS1115 ADC Module
```
Pin Layout:
┌──────────────┐
│ VDD  SCL     │
│ GND  SDA     │
│ ADDR ALRT    │
│ A0   A1      │
│ A2   A3      │
└──────────────┘

Configuration:
- Address: 0x48 (ADDR to GND)
- Channels: Using A0 only
- Gain: ±4.096V range
```

### MPXV7002DP Sensor
```
Pin Layout (3-wire cable):
┌────────────────┐
│  1  2  3       │
└────────────────┘
 │  │  │
 │  │  └─ Pin 3 (Vcc) - Red wire → 5V
 │  └──── Pin 2 (GND) - Black wire → GND
 └─────── Pin 1 (Vout) - White/Yellow wire → ADS1115 A0

Pressure Ports:
- Port 1 (+) → High pressure (after filter) → P2 tube
- Port 2 (-) → Low pressure (before filter) → P1 tube
```

---

## 🔌 Wiring Diagram

### Complete Wiring (7 wires total)

```
┌─────────────┐           ┌──────────────┐
│   ESP32     │           │   ADS1115    │
│             │           │              │
│ 3V3  ───────┼──────────→│ VDD          │
│ GND  ───────┼──────────→│ GND          │
│ GPIO21 ─────┼──────────→│ SDA          │
│ GPIO22 ─────┼──────────→│ SCL          │
│             │           │              │
│ VIN ────────┼───┐       │ A0  ←────────┼─┐
│ GND ────────┼─┐ │       │              │ │
└─────────────┘ │ │       └──────────────┘ │
                │ │                         │
                │ │       ┌──────────────┐  │
                │ │       │   MPXV7002DP │  │
                │ │       │              │  │
                │ └──────→│ Pin 2 (GND)  │  │
                └────────→│ Pin 3 (Vcc)  │  │
                          │ Pin 1 (Vout) │←─┘
                          │              │
                          │ Port 1 (+) ←─┼── P2 tube (high pressure)
                          │ Port 2 (-) ←─┼── P1 tube (low pressure)
                          └──────────────┘
```

### Wire Reference Table

| Connection | Wire Type | Color (typical) | Notes |
|------------|-----------|-----------------|-------|
| ESP32 3V3 → ADS1115 VDD | F-F | Red | 3.3V power |
| ESP32 GND → ADS1115 GND | F-F | Black | Ground #1 |
| ESP32 GPIO21 → ADS1115 SDA | F-F | Blue/Green | I2C data |
| ESP32 GPIO22 → ADS1115 SCL | F-F | Yellow/White | I2C clock |
| ESP32 VIN → MPXV Pin 3 | M-F | Red | 5V power |
| ESP32 GND → MPXV Pin 2 | M-F | Black | Ground #2 |
| ADS1115 A0 → MPXV Pin 1 | M-F | White/Yellow | Analog signal |

---

## 🔨 Step-by-Step Assembly

### Phase 1: Initial Connections (No Enclosure)

**Step 1: Connect ADS1115 to ESP32**

1. **Power connections:**
   ```
   ESP32 3V3 → ADS1115 VDD (Female-Female wire, red)
   ESP32 GND → ADS1115 GND (Female-Female wire, black)
   ```

2. **I2C connections:**
   ```
   ESP32 GPIO21 → ADS1115 SDA (Female-Female wire, blue)
   ESP32 GPIO22 → ADS1115 SCL (Female-Female wire, yellow)
   ```

3. **Verify connections:**
   - All 4 wires firmly seated
   - No crossed connections
   - Pins match diagram above

**Step 2: Connect MPXV to ESP32**

1. **Power connections:**
   ```
   ESP32 VIN → MPXV Pin 3 (Male-Female wire, red)
   ESP32 GND → MPXV Pin 2 (Male-Female wire, black)
   ```

2. **Verify MPXV cable:**
   - Pin 1 (Vout) still free
   - Pin 2 (GND) → ESP32 GND
   - Pin 3 (Vcc) → ESP32 VIN

**Step 3: Connect MPXV to ADS1115**

1. **Analog signal:**
   ```
   MPXV Pin 1 (Vout) → ADS1115 A0 (Male-Female wire, white)
   ```

2. **Final check:**
   - 7 wires total connected
   - MPXV has all 3 pins connected
   - ADS1115 has 5 pins connected
   - ESP32 has connections on both sides

**Step 4: Initial Power-On Test**

1. **Before powering on:**
   - Double-check all connections
   - Ensure no shorts (wires touching)
   - Have multimeter ready

2. **Power on:**
   - Connect USB cable to ESP32
   - Plug into 5V 2A wall adapter
   - ESP32 blue LED should light up

3. **Check voltages with multimeter:**
   ```
   Between ESP32 VIN and GND: ~5.0V ✓
   Between ESP32 3V3 and GND: ~3.3V ✓
   Between MPXV Pin 3 and GND: ~5.0V ✓
   Between MPXV Pin 1 and GND: ~2.5V ✓ (at rest, no tubes)
   ```

4. **If voltages incorrect:**
   - ❌ Power OFF immediately
   - Check wiring against diagram
   - Look for reversed connections
   - Ensure no shorts

---

### Phase 2: Software Upload & Testing

**Step 5: Upload ESPHome Firmware**

1. **Install ESPHome** (if not already installed):
   ```bash
   pip install esphome
   ```

2. **Download configuration** from repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/hvac-filter-monitor.git
   cd hvac-filter-monitor/esphome
   ```

3. **Configure WiFi credentials:**
   ```bash
   cp secrets.yaml.template secrets.yaml
   nano secrets.yaml  # Edit with your WiFi info
   ```

4. **Compile and upload:**
   ```bash
   esphome run hvac-filter-monitor.yaml
   ```

5. **Watch serial output:**
   - ESP32 should boot successfully
   - WiFi should connect
   - I2C should detect ADS1115 at 0x48
   - Sensors should start reporting

**Step 6: Sensor Verification**

1. **Check Home Assistant:**
   - Device should auto-discover
   - Voltage sensor: ~2.5V (at rest)
   - Pressure sensor: ~0.0 inWC (no tubes connected)

2. **Blow test (no tubes):**
   - Gently blow into MPXV Port 1 (+)
   - Voltage should increase (2.5V → 3.0V+)
   - Pressure should increase (0.0 → 0.2+ inWC)
   - Stop blowing → returns to baseline

3. **Reverse blow test:**
   - Blow into MPXV Port 2 (-)
   - Voltage should decrease (2.5V → 2.0V-)
   - Pressure should show negative or zero
   - Confirms bidirectional sensing ✓

---

### Phase 3: Permanent Assembly in Enclosure

**Step 7: Hot Glue Strain Relief**

1. **Prepare workspace:**
   - Heat hot glue gun
   - Have enclosure ready
   - All connections tested and working

2. **Strain relief procedure:**
   ```
   For each Dupont connection:
   1. Apply small dot of hot glue on connector
   2. Glue connector to board (not the pins!)
   3. Add glue on wire ~5mm from connector
   4. Creates strain relief loop
   5. Wait 2 minutes to cool
   ```

3. **Important:**
   - ✓ Use small amounts (removable if needed)
   - ✓ Glue plastic housing, NOT pins
   - ✓ Leave some wire flex for vibration
   - ✗ DON'T cover entire connector (servicing)
   - ✗ DON'T glue pins directly

**Step 8: Enclosure Mounting**

1. **Component placement in enclosure:**
   ```
   Layout (top view):
   ┌──────────────────────────┐
   │  [ESP32]                 │
   │                          │
   │      [ADS1115]  [MPXV]  │← Near tube holes
   │                          │
   │  [USB cutout]            │
   └──────────────────────────┘
   ```

2. **Mount components:**
   - ESP32: Hot glue or standoffs
   - ADS1115: Hot glue to platform
   - MPXV: Near tube exit holes (hot glue)

3. **Cable routing:**
   - Bundle wires with small zip-tie
   - Route along enclosure edges
   - Avoid crossing over components
   - Leave USB port accessible

**Step 9: Tube Connection**

1. **Tube holes:**
   - Two 7-8mm holes (or single 12×8mm slot)
   - Position near MPXV sensor
   - Accessible from outside enclosure

2. **Connect pressure tubes:**
   ```
   P1 tube (from HVAC low pressure tap):
   → Through enclosure hole
   → Push onto MPXV Port 2 (reference/-)
   → Snug fit on 3mm nipple
   
   P2 tube (from HVAC high pressure tap):
   → Through enclosure hole  
   → Push onto MPXV Port 1 (positive/+)
   → Snug fit on 3mm nipple
   ```

3. **Tube seating:**
   - Push firmly until tube bottoms out
   - Twist slightly while pushing
   - Tug gently to verify secure
   - Should not slip off easily

**Step 10: Final Assembly**

1. **Close enclosure:**
   - Route USB cable through port cutout
   - Tubes exit through designated holes
   - Snap or screw lid closed
   - Verify ventilation slots clear

2. **External connections:**
   - USB power → wall outlet
   - P1 tube → HVAC return tap (before filter)
   - P2 tube → HVAC supply tap (after filter)

3. **Mount to HVAC:**
   - Use wall bracket (if provided)
   - Or mount directly to air handler panel
   - Secure with screws or adhesive
   - Protect from physical damage

---

## ✅ Testing

### Functional Test Checklist

```
Power Tests:
☐ ESP32 LED lights up
☐ ESP32 boots (serial monitor shows output)
☐ WiFi connects successfully
☐ Home Assistant discovers device

Sensor Tests:
☐ Voltage sensor reads ~2.5V at rest
☐ Blow test increases voltage to 3.0V+
☐ Pressure sensor shows correct conversion
☐ I2C communication working (no errors)

Mechanical Tests:
☐ Tubes push-fit onto MPXV nipples securely
☐ USB cable fits through enclosure cutout
☐ Enclosure lid closes properly
☐ Ventilation slots unobstructed

Integration Tests:
☐ All sensors appear in Home Assistant
☐ Pressure updates in real-time
☐ "Mark Filter Changed" button works
☐ Statistics tracking functional
```

### Expected Readings

| Condition | Voltage | Pressure | Notes |
|-----------|---------|----------|-------|
| No tubes connected | 2.5-2.6V | ~0.0 inWC | Baseline |
| Tubes connected, HVAC OFF | 2.5-2.6V | 0.0-0.05 inWC | Static pressure |
| HVAC ON, clean filter | 2.6-2.7V | 0.08-0.15 inWC | Normal operation |
| HVAC ON, dirty filter | 2.8-3.0V | 0.40-0.60 inWC | Change filter! |

---

## 🐛 Troubleshooting

### No Power / LED Not Lit

**Symptoms:** ESP32 LED doesn't light when plugged in

**Checks:**
- ✓ USB cable connected to ESP32
- ✓ Wall adapter plugged into outlet
- ✓ Outlet has power (test with phone charger)
- ✓ USB cable is data+power (some are power-only)

**Solution:** Try different USB cable and wall adapter

---

### WiFi Not Connecting

**Symptoms:** ESP32 boots but can't connect to WiFi

**Checks:**
- ✓ SSID and password correct in secrets.yaml
- ✓ WiFi is 2.4GHz (ESP32 doesn't support 5GHz)
- ✓ Router is within range
- ✓ WiFi signal strength (move closer to router)

**Solution:** Use fallback AP mode to reconfigure WiFi

---

### I2C Device Not Found

**Symptoms:** Log shows "ADS1115 not found at address 0x48"

**Checks:**
- ✓ SDA/SCL wires connected correctly
- ✓ ADS1115 powered (3.3V on VDD pin)
- ✓ No loose connections
- ✓ ADDR pin on ADS1115 connected to GND (address 0x48)

**Solution:** Re-seat I2C wires, check power

---

### Pressure Reads Zero Always

**Symptoms:** Pressure always shows 0.00 inWC even when HVAC runs

**Checks:**
- ✓ Tubes connected to HVAC taps
- ✓ Tubes not kinked or blocked
- ✓ Pressure taps sealed with foil tape
- ✓ MPXV Vout wire connected to ADS1115 A0

**Solution:** Check for air leaks in tubing connections

---

### Pressure Reads Negative

**Symptoms:** Pressure shows negative value when HVAC runs

**Cause:** Tubes are reversed (P1 and P2 swapped)

**Solution:**
- Swap tube connections at MPXV sensor
- P1 (before filter) → Port 2 (reference/-)
- P2 (after filter) → Port 1 (positive/+)

---

## 📚 Next Steps

After successful assembly:

1. **Install pressure taps** on HVAC unit → See [INSTALLATION.md](INSTALLATION.md)
2. **Calibrate system** with clean filter → See main README
3. **Set up Home Assistant** dashboards → See [HOME_ASSISTANT.md](HOME_ASSISTANT.md)

---

**Assembly complete! Ready for HVAC installation!** ✅
