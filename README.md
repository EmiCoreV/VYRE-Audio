# VYRE Audio

VYRE Audio is a free room calibration application powered by an independent native DSP engine, designed for Denon and Marantz AV receivers with Audyssey support.

Using acoustic measurement data, VYRE calculates equalization, speaker levels, distances, crossover settings, subwoofer polarity and multi-subwoofer integration to create an optimized calibration for your individual listening environment.

Measurements can be imported from original MultEQ Editor App calibration files or performed directly within VYRE Audio using the built-in Measurement Wizard on compatible receivers.

Completed calibrations can be exported as Audyssey calibration files or uploaded directly to compatible AV receivers.

VYRE Audio operates independently and does not require a separate REW installation for native measurement processing, optimization or calibration.

## Features

### Native DSP & Calibration

- Independent native DSP and calibration engine.
- Advanced multi-subwoofer optimization.
- Standard, SWMIX and Directional Bass support.
- Directional-to-SWMIX conversion and optimization.
- Phase-aware speaker and subwoofer integration.
- Automatic crossover, distance, level and polarity optimization.
- Adaptive integration evaluation and local cancellation analysis.
- Configurable room-mode correction.
- Optional Midrange Compensation.
- Custom target curves and manual PEQ adjustments.
- Global and speaker-group-specific target curve assignment.
- Target Curve Studio and built-in calibration presets.
- Configurable correction frequency limits.
- MLP-focused speaker level matching.

### AVR Integration & Measurements

- Built-in native Measurement Wizard.
- Selective speaker measurements.
- Original MultEQ Editor App ADY import.
- Audyssey-compatible calibration file export.
- Direct calibration upload to compatible Denon and Marantz receivers.
- Receiver discovery and saved receiver management.
- Optional REW measurement integration.

### Visualization & Analysis

- Detailed original, target and calculated response curves.
- Phase-aware coherent sum visualization.
- Interactive crossover preview.
- Graphical speaker layout overview.
- Detailed calibration diagnostics.
- Standalone interactive HTML calibration reports.

### Application & Customization

- Native DSP processing in a dedicated background worker.
- Live calibration progress and activity logs.
- Built-in automatic update system.
- Customizable user interface with multiple built-in themes.
- Community themes, plugins and independent calibration engines.
- Cross-platform desktop application.

## Supported Platforms

- **Windows (x64)**
- **macOS (Apple Silicon / ARM64)**
- **macOS (Intel / x64)**
- **Linux (x64) — Experimental**
- **Linux (ARM64) — Experimental**

## Installation

**Windows:** Download and run the EXE installer.

**macOS:** Open the DMG file and move VYRE Audio to your Applications folder.

**Linux:** Extract the TAR.GZ archive and launch the application. Linux builds are currently experimental.

All builds include the required application runtime. Node.js, npm and other development tools do not need to be installed separately.

The Windows installer is unsigned. The macOS application is ad-hoc signed but not Apple-notarized. Operating system security warnings may therefore appear.

## Community Extensions

VYRE Audio provides a dedicated extension ecosystem, allowing community developers to expand the application beyond its built-in functionality.

### Community Theme SDK

Create custom themes and personalize the appearance of VYRE Audio.

Themes can introduce unique color schemes, backgrounds, visual styles and interface designs without modifying the application's native calibration engine.

### Community Plugin SDK

Extend VYRE Audio through the Universal Extension API.

Supported capabilities include:

- Custom calibration features and workflows.
- Custom target curves.
- External measurement integration.
- Access to supported native DSP interfaces.
- Read-only access to completed native calibration results.
- Access to available original, target, final, combined and coherent response curves.
- Integration with REW through its supported local API.
- Additional analysis, visualization and export functionality.

Access to protected functionality and calibration results is controlled through the application's permission system.

### Engine API 2

Develop independent calibration engines and alternative optimization workflows.

The Engine API allows developers to introduce their own calibration approaches while utilizing the supported application infrastructure and export interfaces.

Community engines operate independently of VYRE's built-in native DSP engine.

### Developer Documentation

- [Theme SDK Documentation](https://github.com/EmiCoreV/VYRE-Audio/blob/main/VYRE_THEME_SDK.md)
- [Plugin and Engine SDK Documentation](https://github.com/EmiCoreV/VYRE-Audio/blob/main/VYRE_PLUGIN_ENGINE_SDK.md)

Third-party extensions operate within the application's permission, security and validation rules. Only install extensions from sources you trust.

## Measurement Accuracy & Compatibility

VYRE Audio uses acoustic measurement data and mathematical models to calculate and optimize calibration results.

Final response curves, coherent sum visualizations and interactive crossover previews are model-based predictions, not direct measurements of the calibrated receiver.

Actual acoustic results depend on the receiver, loudspeakers, subwoofers, room acoustics, measurement quality and physical speaker placement.

Native measurements and direct AVR uploads are subject to receiver compatibility. Feature availability may vary between receiver generations and Audyssey implementations.

## Important Safety Notice

Before listening to any content after uploading a calibration directly to your AVR, perform a low-volume test sweep using HouseCurve, REW or another suitable measurement tool.

If you encounter abnormal sounds or distortion, stop immediately, do not use the calibration and report the issue.

## License and Copyright

Copyright © 2026 Emelie / EmiCoreV. All rights reserved.

VYRE Audio is free to use and is proprietary software. Providing the application free of charge does not make it open source.

The availability of community SDKs and extension interfaces does not change the proprietary licensing of VYRE Audio or its native DSP engine.

No additional rights to redistribute, modify or publish the proprietary source code are granted without express permission.

Third-party components are subject to their respective licenses. See the [Third-Party Notices](https://github.com/EmiCoreV/VYRE-Audio/blob/main/THIRD_PARTY_NOTICES.md) and [VYRE License Notice](https://github.com/EmiCoreV/VYRE-Audio/blob/main/VYRE-LICENSE-NOTICE.md) for further information.

Corresponding third-party source packages are provided alongside the applicable releases.
