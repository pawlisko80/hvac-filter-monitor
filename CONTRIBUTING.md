# Contributing to HVAC Filter Monitor

Thank you for your interest in contributing! This project welcomes contributions from everyone.

## How to Contribute

### Reporting Bugs

If you find a bug, please open an issue with:
- Clear description of the problem
- Steps to reproduce
- Expected vs actual behavior
- Hardware configuration (ESP32 model, HVAC type)
- ESPHome logs (if applicable)
- Photos of installation (if relevant)

### Suggesting Enhancements

Feature requests are welcome! Please open an issue describing:
- The problem you're trying to solve
- Your proposed solution
- Any alternative approaches considered
- How this benefits other users

### Code Contributions

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/amazing-feature`)
3. **Make your changes**
4. **Test thoroughly** (flash to real hardware if possible)
5. **Commit with clear messages** (`git commit -m 'Add amazing feature'`)
6. **Push to your fork** (`git push origin feature/amazing-feature`)
7. **Open a Pull Request**

### Pull Request Guidelines

- **One feature per PR** (keeps reviews focused)
- **Update documentation** if behavior changes
- **Test on real hardware** when possible
- **Follow existing code style** (consistent formatting)
- **Add comments** for complex logic
- **Update README** if adding new features

### Documentation Contributions

Documentation improvements are highly valued!

- Fix typos or unclear instructions
- Add photos of your installation
- Create guides for different HVAC models
- Improve troubleshooting steps
- Translate to other languages

### Sharing Your Build

We love seeing successful installations! Please share:
- Photos of your setup
- Unique enclosure designs
- Different HVAC model installations
- Creative mounting solutions
- Lessons learned during installation

**How to share:**
- Open a "Show and Tell" issue
- Include photos and description
- Tag with `showcase` label

## Development Setup

### ESPHome Development

```bash
# Install ESPHome
pip install esphome

# Clone repository
git clone https://github.com/yourusername/hvac-filter-monitor.git
cd hvac-filter-monitor

# Copy secrets template
cp secrets.yaml.template secrets.yaml
# Edit secrets.yaml with your credentials

# Test compilation
esphome compile esphome-hvac-filter.yaml

# Flash to device
esphome run esphome-hvac-filter.yaml
```

### Testing Changes

- Test on actual ESP32 hardware (simulation not sufficient)
- Verify Home Assistant integration works
- Check all sensors report correctly
- Test with both clean and dirty filter scenarios
- Verify OTA updates work

## Code Style

### YAML

- Use 2 spaces for indentation (no tabs)
- Add comments for complex logic
- Group related sensors together
- Use descriptive sensor names
- Include units of measurement

### Markdown

- Use proper heading hierarchy
- Include code blocks with syntax highlighting
- Add tables for comparison data
- Use emoji sparingly (enhance, don't distract)
- Keep line length reasonable (80-100 chars)

### Python (if adding scripts)

- Follow PEP 8 style guide
- Add docstrings to functions
- Include type hints where helpful
- Write unit tests for complex logic

## Project Structure

```
hvac-filter-monitor/
├── README.md                    # Main project documentation
├── LICENSE                      # MIT license
├── .gitignore                   # Git ignore rules
├── CONTRIBUTING.md              # This file
├── esphome-hvac-filter.yaml    # Main ESPHome config
├── secrets.yaml.template        # Template for credentials
├── docs/                        # Documentation
│   ├── installation-guide.md
│   ├── hardware-assembly.md
│   ├── troubleshooting.md
│   └── ...
├── hardware/                    # Hardware files
│   └── enclosure/
│       ├── README.md
│       └── *.stl               # 3D printable files
└── examples/                    # Example configurations
    └── home-assistant/
        └── dashboard.yaml      # Lovelace dashboard
```

## Community Guidelines

### Be Respectful

- Treat all contributors with respect
- Welcome newcomers and help them get started
- Assume good intentions
- Provide constructive feedback
- Focus on the idea, not the person

### Be Helpful

- Answer questions when you can
- Share your experiences
- Document your solutions
- Help others troubleshoot
- Point to relevant documentation

### Quality Standards

- Test your changes before submitting
- Write clear commit messages
- Update documentation
- Respond to code review feedback
- Fix your own bugs when reported

## Recognition

Contributors will be recognized in:
- GitHub contributors list
- Project README (for significant contributions)
- Release notes (for features in releases)

## Questions?

- Open a discussion thread
- Join our community chat (link TBD)
- Ask in pull request comments
- Email maintainers (see README)

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

**Thank you for making HVAC Filter Monitor better!** 🎉
