# Quick Start Guide

Get your HVAC filter monitor up and running in 30 minutes!

## ⚡ Prerequisites

- [ ] ESP32 DevKit board
- [ ] ADS1115 ADC module  
- [ ] MPXV7002DP pressure sensor
- [ ] 7 Dupont wires
- [ ] USB power adapter
- [ ] Home Assistant instance running

## 🚀 5-Step Installation

### Step 1: Wire Electronics (10 minutes)

Connect 7 wires inside your enclosure:

```
ESP32 → ADS1115:
- GPIO21 → SDA
- GPIO22 → SCL
- 3V3 → VDD
- GND → GND

ESP32 → MPXV:
- VIN → Pin 3 (Vcc)
- GND → Pin 2

ADS1115 → MPXV:
- A0 → Pin 1 (Vout)
```

Hot glue all connections for strain relief.

### Step 2: Flash ESP32 (5 minutes)

```bash
# Install ESPHome
pip install esphome

# Copy secrets template
cp secrets.yaml.template secrets.yaml

# Edit secrets with your WiFi credentials
nano secrets.yaml

# Flash ESP32
esphome run esphome-hvac-filter.yaml
```

Device will appear in Home Assistant automatically!

### Step 3: Install HVAC Taps (10 minutes)

**⚠️ Turn OFF HVAC at breaker!**

1. Find filter location in your air handler
2. Drill two 3/16" holes on side panel:
   - **P1 (LOW)**: 2-4" from floor, BEFORE filter
   - **P2 (HIGH)**: 8-12" from floor, AFTER filter
3. Install brass fittings (1/8" NPT)
4. Seal with HVAC foil tape
5. Connect 1/8" ID tubing

See [Installation Guide](docs/installation-guide.md) for detailed instructions.

### Step 4: Connect Tubes (2 minutes)

```
P1 fitting → tube → MPXV Port 2 (reference)
P2 fitting → tube → MPXV Port 1 (positive)
```

**CRITICAL:** Correct ports or readings will be negative!

### Step 5: Calibrate (3 minutes)

1. Install brand new filter
2. Run HVAC for 10 minutes
3. Note pressure reading in Home Assistant
4. Edit `esphome-hvac-filter.yaml`:
   ```yaml
   clean_filter_pressure: "0.12"  # Your measured value
   dirty_filter_threshold: "0.48"  # 4× baseline
   ```
5. Re-flash ESP32

**Done!** 🎉 System is now monitoring your filter!

## 📊 What to Expect

**Clean filter:** 0.08-0.15 inWC
**Getting dirty:** 0.20-0.35 inWC  
**Needs replacement:** 0.40-0.60 inWC
**Critical:** >0.60 inWC

Home Assistant will alert when threshold exceeded!

## 🔧 Troubleshooting

| Problem | Solution |
|---------|----------|
| Reading always zero | Check MPXV power (Pin 3 = 5V) |
| Negative reading | Swap tubes at MPXV sensor |
| No WiFi connection | Check secrets.yaml credentials |
| Device offline | Check USB power |

See full [Troubleshooting Guide](docs/troubleshooting.md)

## 📚 Full Documentation

- [Complete Installation Guide](docs/installation-guide.md)
- [Hardware Assembly](docs/hardware-assembly.md)
- [ESPHome Configuration](docs/esphome-configuration.md)
- [Home Assistant Setup](docs/home-assistant-setup.md)

## 💬 Need Help?

- Open a GitHub issue
- Check existing issues for solutions
- Join community discussions

---

**Happy monitoring!** Your HVAC will thank you! 🌡️
