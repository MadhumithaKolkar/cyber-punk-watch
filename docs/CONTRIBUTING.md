# Contributing

Bug reports, hardware measurements, documentation fixes, and firmware improvements are all welcome.

## Report a problem

Open an issue and include:

- What you expected and what happened
- Your ESP32-C3 board, OLED, and charging module, with photos if possible
- Your wiring, if it differs from [WIRING.md](WIRING.md)
- Arduino IDE, ESP32 core, and U8g2 versions
- Serial Monitor output

Remove Wi-Fi names, passwords, and API keys first.

## Share a hardware measurement

Measurements that resolve an [open verification item](HARDWARE.md#open-verification-items) are especially useful. State the item number, the exact part tested, how you measured it, and the result. Include a photo or a datasheet link where possible.

Do not run tests that short, overcharge, or over-discharge a LiPo cell.

## Submit a change

1. Fork the repository and create a branch.
2. Keep each pull request to one topic.
3. Test firmware changes on hardware, and say which board and display you used. If you could not test, say so.
4. Update the documentation if you change pins, libraries, or behavior.
5. Open a pull request that explains what changed and why.

## Documentation style

- Do not present untested connections or features as working.
- Keep planned features separate from implemented ones.
- Write pin names as `GPIO 8`, and use the component names in [HARDWARE.md](HARDWARE.md).
- Include a safety warning wherever battery or charging connections are described.
- Do not use em dashes.

## Licensing

Contributions are released under this repository's [MIT License](../LICENSE). Only submit work that you have the right to share.

The original [SMARTWATCH-PRO-V1](https://github.com/surajmaru/SMARTWATCH-PRO-V1) project had no license as of December 2026. Do not copy its code, images, or firmware here without its author's permission.
