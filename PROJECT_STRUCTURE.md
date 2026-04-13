# Project Structure

```
hvac-filter-monitor/
│
├── README.md                          # Main project documentation
├── LICENSE                            # MIT License
├── CHANGELOG.md                       # Version history
├── .gitignore                         # Git ignore rules
│
├── esphome/                           # ESPHome configuration
│   ├── hvac-filter-monitor.yaml      # Main ESPHome config (v2.0.0)
│   └── secrets.yaml.template         # WiFi/API credentials template
│
├── hardware/                          # Hardware documentation
│   ├── BOM.md                        # Bill of Materials
│   ├── wiring/                       # Wiring diagrams
│   │   └── (Add your wiring diagrams here)
│   └── enclosure/                    # 3D printable enclosure
│       └── (Add STL files when ready)
│
├── docs/                              # Documentation
│   ├── ASSEMBLY.md                   # Hardware assembly guide
│   ├── INSTALLATION.md               # HVAC installation guide
│   ├── CONFIGURATION.md              # Advanced configuration
│   ├── HOME_ASSISTANT.md             # Home Assistant integration
│   ├── TROUBLESHOOTING.md            # Common issues
│   └── API.md                        # API reference
│
└── images/                            # Project images
    └── (Add photos of your installation)
```

## Quick Navigation

### Getting Started
1. Read [README.md](README.md) for project overview
2. Review [hardware/BOM.md](hardware/BOM.md) for parts list
3. Follow [docs/ASSEMBLY.md](docs/ASSEMBLY.md) to build electronics
4. Follow [docs/INSTALLATION.md](docs/INSTALLATION.md) for HVAC setup

### Configuration
- ESPHome config: [esphome/hvac-filter-monitor.yaml](esphome/hvac-filter-monitor.yaml)
- WiFi setup: Copy `esphome/secrets.yaml.template` to `secrets.yaml`
- Advanced settings: [docs/CONFIGURATION.md](docs/CONFIGURATION.md)

### Hardware
- Components list: [hardware/BOM.md](hardware/BOM.md)
- Wiring: [docs/ASSEMBLY.md](docs/ASSEMBLY.md)
- Enclosure: [hardware/enclosure/](hardware/enclosure/) (STL files)

### Support
- Common issues: [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)
- GitHub Issues: [Report a bug](https://github.com/YOUR_USERNAME/hvac-filter-monitor/issues)

## File Descriptions

| File | Purpose |
|------|---------|
| `README.md` | Project overview, quick start guide |
| `LICENSE` | MIT License terms |
| `CHANGELOG.md` | Version history and changes |
| `.gitignore` | Files to exclude from Git |
| `esphome/hvac-filter-monitor.yaml` | Main ESPHome firmware configuration |
| `esphome/secrets.yaml.template` | Template for WiFi/API credentials |
| `hardware/BOM.md` | Complete parts list with links |
| `docs/ASSEMBLY.md` | Step-by-step hardware assembly |
| `docs/INSTALLATION.md` | HVAC pressure tap installation |
| `docs/CONFIGURATION.md` | Advanced configuration options |
| `docs/HOME_ASSISTANT.md` | Home Assistant setup |
| `docs/TROUBLESHOOTING.md` | Common problems and solutions |
| `docs/API.md` | ESPHome API reference |

## Version Information

- **Current Version:** 2.0.0
- **ESPHome Version:** Latest (2024.x compatible)
- **Home Assistant:** 2024.x or later recommended
- **Last Updated:** 2026-04-13
