# Bill of Materials (BOM)

Complete list of components needed to build the HVAC Filter Monitor.

## Core Electronics

| Component | Description | Quantity | Unit Price | Total | Source | Notes |
|-----------|-------------|----------|------------|-------|--------|-------|
| **ESP32 DevKit** | ESP32-DevKitC-32E, 38-pin with male headers | 1 | $8-12 | $8-12 | Amazon, AliExpress | Any ESP32 DevKit works |
| **ADS1115** | 16-bit I2C ADC module, address 0x48 | 1 | $7-10 | $7-10 | Amazon, Adafruit | Must be ADS1115, not ADS1015 |
| **MPXV7002DP** | Freescale differential pressure sensor ±2kPa | 1 | $10-15 | $10-15 | Digi-Key, Mouser, Amazon | Includes 3-wire cable |

**Electronics Subtotal: $25-37**

---

## Tubing & Fittings

| Component | Description | Quantity | Unit Price | Total | Source | Notes |
|-----------|-------------|----------|------------|-------|--------|-------|
| **PVC Tubing** | USA Sealing ZUSA-HT-116, 1/8" ID × 1/4" OD, 10ft | 1 | $10-15 | $10-15 | Amazon | FDA-approved, clear |
| **Brass Fittings** | MAACFLOW 1/8" NPT male to 1/8" barb (Pack of 2) | 1 | $6-10 | $6-10 | Amazon | Corrosion-resistant |
| **HVAC Foil Tape** | Aluminum foil tape, 2" width | 1 | $8-12 | $8-12 | Hardware store | For sealing taps |
| **Teflon Tape** | White PTFE thread seal tape | 1 | $2-3 | $2-3 | Hardware store | Optional but recommended |

**Tubing & Fittings Subtotal: $26-40**

---

## Wiring & Connectors

| Component | Description | Quantity | Unit Price | Total | Source | Notes |
|-----------|-------------|----------|------------|-------|--------|-------|
| **Dupont Wires** | Female-to-Female jumper wires | 4 | Included | $0 | Usually with ESP32/ADS1115 | 3V3, GND, SDA, SCL |
| **Dupont Wires** | Male-to-Female jumper wires | 3 | Included | $0 | Usually with boards | VIN, GND, A0 |
| **Jumper Wire Kit** | If not included with boards | 1 | $5 | $5 | Amazon (if needed) | 40pcs M-F & F-F |

**Wiring Subtotal: $0-5**

---

## Power Supply

| Component | Description | Quantity | Unit Price | Total | Source | Notes |
|-----------|-------------|----------|------------|-------|--------|-------|
| **USB Wall Adapter** | 5V 2A USB power adapter | 1 | $6-8 | $6-8 | Amazon, reuse phone charger | 2A minimum |
| **Micro-USB Cable** | 6ft Micro-USB cable | 1 | $4-6 | $4-6 | Amazon, reuse existing | Data + power capable |

**Power Subtotal: $10-14** (or $0 if reusing existing)

---

## Enclosure & Hardware

| Component | Description | Quantity | Unit Price | Total | Source | Notes |
|-----------|-------------|----------|------------|-------|--------|-------|
| **3D Printed Enclosure** | PETG 3-part enclosure (main, lid, bracket) | 1 | $5 | $5 | Self-print | STL files in `/hardware/enclosure/` |
| **Hot Glue Sticks** | For strain relief | 5-10 | $0.10 | $1 | Hardware store | Standard size |
| **Zip Ties** | Small 4" zip ties for cable management | 10 | $0.10 | $1 | Hardware store | Pack of 100 usually $3-5 |
| **M3 Screws** | For enclosure assembly (optional) | 4 | $0.10 | $0.40 | Hardware store | If using screw closure |

**Enclosure Subtotal: $7-8**

---

## Tools (One-Time Purchase)

*These are only needed if you don't already have them.*

| Tool | Description | Unit Price | Source | Notes |
|------|-------------|------------|--------|-------|
| **Cordless Drill** | Any cordless drill | $30-60 | Hardware store | If not owned |
| **Drill Bit Set** | Includes 3/16" (4.76mm) bit | $10-15 | Hardware store | Standard HSS bits |
| **File Set** | For deburring holes | $8-12 | Hardware store | Small metal file |
| **Hot Glue Gun** | For strain relief | $5-10 | Craft store | Low-temp or high-temp |
| **Multimeter** | For testing voltages | $10-20 | Amazon, Harbor Freight | Digital, basic model |
| **Wire Strippers** | If modifying wires | $8-12 | Hardware store | Optional |
| **Adjustable Wrench** | For tightening fittings | $8-12 | Hardware store | 6" or 8" size |

**Tools Subtotal: $79-143** (if buying all new)

---

## Grand Total

| Category | Cost |
|----------|------|
| **Core Electronics** | $25-37 |
| **Tubing & Fittings** | $26-40 |
| **Wiring** | $0-5 |
| **Power Supply** | $0-14 (reuse existing or buy new) |
| **Enclosure** | $7-8 |
| **TOTAL** | **$58-104** |

**Typical Cost (with reused USB charger): ~$65-75**

---

## Purchasing Links

### Recommended Vendors

**Amazon (US):**
- ESP32 DevKit: Search "ESP32 DevKit C 38 pin"
- ADS1115: Search "ADS1115 16-bit ADC module"
- MPXV7002DP: Search "MPXV7002DP pressure sensor"
- USA Sealing Tubing: "USA Sealing ZUSA-HT-116"
- MAACFLOW Fittings: "MAACFLOW Brass 1/8 NPT to 1/8 Barb"

**Electronic Component Suppliers:**
- Digi-Key (digikey.com)
- Mouser (mouser.com)
- Adafruit (adafruit.com)
- SparkFun (sparkfun.com)

**Hardware Stores:**
- Home Depot, Lowe's, Ace Hardware (HVAC foil tape, Teflon tape)
- Local hardware stores

**AliExpress / eBay:**
- ESP32, ADS1115 (cheaper, longer shipping 2-4 weeks)
- Use for non-critical components only

---

## Component Substitutions

### ESP32 Board
- ✅ Any ESP32 DevKit (30-pin or 38-pin)
- ✅ ESP32-WROOM-32, ESP32-DevKitC
- ❌ ESP8266 (different pinout, not recommended)

### ADC Module
- ✅ **ADS1115 only** (16-bit required)
- ❌ ADS1015 (12-bit, insufficient resolution)
- ❌ ESP32 built-in ADC (noisy, affected by WiFi)

### Pressure Sensor
- ✅ MPXV7002DP (±2 kPa differential)
- ⚠️ MPXV7002GC6U (same sensor, different package)
- ❌ MPXV5004 (gauge pressure, not differential)
- ❌ MPXV7007DP (±7 kPa, less resolution at low pressure)

### Tubing
- ✅ 1/8" ID × 1/4" OD PVC or vinyl tubing
- ✅ Any FDA-approved food-grade tubing
- ⚠️ 1/6" ID (requires hose clamps, see docs)
- ❌ 1/4" ID (too loose, will leak)

### Fittings
- ✅ 1/8" NPT male to 1/8" barb (brass preferred)
- ✅ Stainless steel fittings (corrosion-resistant)
- ⚠️ Plastic fittings (cheaper but less durable)

---

## Optional Upgrades

| Component | Description | Cost | Benefit |
|-----------|-------------|------|---------|
| **Temperature Sensor** | DS18B20 waterproof | $5-8 | Temperature compensation |
| **Humidity Sensor** | DHT22 or BME280 | $8-15 | Relative humidity tracking |
| **OLED Display** | 0.96" I2C OLED | $5-8 | Local display (no HA needed) |
| **Backup Battery** | 18650 Li-ion + holder | $15-20 | Runtime during power outage |
| **PCB** | Custom PCB | $10-15 | Cleaner assembly |

---

## Bulk Discounts

If building multiple units:

| Quantity | Discount | Notes |
|----------|----------|-------|
| 1 unit | Full price | $65-75 typical |
| 3 units | ~15% | Bulk wire, tubing savings |
| 5 units | ~25% | AliExpress pricing for electronics |
| 10 units | ~35% | PCB fabrication becomes cost-effective |

---

## Version History

- **v2.0 (2026-04-13):** Updated to ADS1115 (was SparkFun BOB-12009)
- **v1.5 (2026-03-XX):** Added USA Sealing tubing specification
- **v1.0 (2026-02-XX):** Initial BOM

---

## Notes

1. **Prices accurate as of April 2026** - expect variations
2. **Shipping costs not included** in estimates
3. **Sales tax not included** (varies by location)
4. **Bulk discounts available** for multiple units
5. **Used/surplus parts** can reduce costs significantly

---

**Total Project Cost: ~$65-75 (typical) or ~$58-104 (range)**

This is significantly cheaper than commercial HVAC filter monitors ($150-300) and provides better integration with Home Assistant! 🎉
