# VYRE Audio

VYRE Audio is a free room calibration application powered by an independent native DSP engine, designed for Denon and Marantz AV receivers with Audyssey support.

Using acoustic measurement data, VYRE automatically optimizes equalization, speaker levels, distances, crossover settings, subwoofer polarity and multi-subwoofer integration.

VYRE operates independently and does not require REW for native calibration.

## Features

- Independent native DSP engine with advanced room correction and multi-subwoofer optimization.
- Import and processing of original MultEQ Editor App ADY files.
- Native acoustic measurements through the built-in Measurement Wizard.
- ADY export and direct calibration upload to compatible AV receivers.
- Integrated AVR Suite for receiver management.
- Custom target curves, calibration presets and manual PEQ adjustments.
- Detailed response visualization, interactive crossover previews and HTML calibration reports.
- Optional REW integration.
- Customizable user interface and built-in update system.
- Community plugin, theme and calibration engine support.

## Supported Platforms

- **Windows (x64)**
- **macOS (Apple Silicon / ARM64)**
- **macOS (Intel / x64)**
- **Linux (x64) — Experimental**
- **Linux (ARM64) — Experimental**

## Installation

**Windows:** Download and run the EXE installer.

**macOS:** Open the DMG file and move VYRE Audio to your Applications folder.

**Linux:** Extract the TAR.GZ archive and launch the application.

All builds include the required application runtime. Node.js, npm and other development tools do not need to be installed separately.

The Windows installer is unsigned. The macOS application is ad-hoc signed but not Apple-notarized. Operating system security warnings may therefore appear.

## Community Extensions

VYRE Audio provides dedicated SDKs for community developers.

- **Community Theme SDK:** Create custom themes and personalize the VYRE Audio interface.
- **Community Plugin SDK:** Extend VYRE with additional functionality, custom target curves, external measurement integration, calibration result access and custom analysis or export workflows.
- **Engine API 2:** Develop independent calibration engines and alternative optimization workflows.

### Documentation

- [Theme SDK Documentation](https://github.com/EmiCoreV/VYRE-Audio/blob/main/VYRE_THEME_SDK.md)
- [Plugin and Engine SDK Documentation](https://github.com/EmiCoreV/VYRE-Audio/blob/main/VYRE_PLUGIN_ENGINE_SDK.md)

Third-party extensions operate within the application's permission, security and validation rules. Only install extensions from sources you trust.

## Compatibility & Safety

Native measurements and direct AVR uploads depend on receiver compatibility. Calculated response curves are model-based predictions, not actual AVR measurements.

After uploading a calibration directly to your AVR, always perform a low-volume test sweep before listening to any content. If you encounter abnormal sounds or distortion, stop immediately and report the issue.

## License and Copyright

Copyright © 2026 Emelie / EmiCoreV. All rights reserved.

VYRE Audio is free to use and is proprietary software. Providing the application free of charge does not make it open source.

No additional rights to redistribute, modify or publish the proprietary source code are granted without express permission.

Third-party components are subject to their respective licenses. See the [Third-Party Notices](https://github.com/EmiCoreV/VYRE-Audio/blob/main/THIRD_PARTY_NOTICES.md) and [VYRE License Notice](https://github.com/EmiCoreV/VYRE-Audio/blob/main/VYRE-LICENSE-NOTICE.md) for further information.

Corresponding third-party source packages are provided alongside the applicable releases.
