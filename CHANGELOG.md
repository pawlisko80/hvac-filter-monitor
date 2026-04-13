# Changelog

All notable changes to this project will be documented in this file.

## [2.0.0] - 2026-04-13

### Changed
- **MAJOR:** Switched from SparkFun BOB-12009 voltage divider to ADS1115 16-bit ADC
  - 16× better resolution (65,536 vs 4,096 steps)
  - ±2mV accuracy vs ±50mV
  - I2C digital signal immune to EMI
  - No voltage division math needed
  - Direct 0-5V input support

### Added
- Comprehensive ESPHome configuration with latest best practices
- Long-term baseline tracking for system degradation detection
- Filter runtime hours tracking
- Estimated days until filter change
- Filter change history with statistics
- System degradation alerts
- Multiple diagnostic sensors (WiFi signal, uptime, etc.)
- Web server for diagnostics
- Complete GitHub repository structure
- Detailed assembly guide (ASSEMBLY.md)
- Comprehensive installation guide (INSTALLATION.md)
- Bill of Materials (BOM.md)
- Wiring diagrams and hardware documentation

### Fixed
- Corrected pressure tap placement (3" and 9" from floor for upflow units)
- Filter position accurately identified from user photos
- Improved noise filtering with quantile filter
- Better WiFi stability with longer reboot timeout

## [1.0.0] - 2026-02-XX

### Initial Release
- Basic ESP32 + SparkFun BOB-12009 + MPXV7002DP implementation
- Simple ESPHome configuration
- Basic pressure monitoring
- Home Assistant integration

---

## Version Numbering

This project uses [Semantic Versioning](https://semver.org/):
- MAJOR version for incompatible hardware/API changes
- MINOR version for backwards-compatible functionality additions
- PATCH version for backwards-compatible bug fixes
