# ESPFlight

**An open-source platform for learning, building, and developing drones.**

**Learn. Build. Fly.**

[Website](https://espflight.com) · [Build v1.0](https://github.com/espflight/docs/blob/main/BUILD_V1.0.md) · [Documentation](https://espflight.com/docs/) · [Firmware](https://github.com/espflight/firmware) · [Hardware Reference](https://github.com/espflight/hardware) · [Application](https://github.com/espflight/application)

ESPFlight brings together open-source flight firmware, open hardware reference designs, documentation, and the ESPFlight Application to provide a practical foundation for creating and exploring ESP-based drone systems.

ESPFlight is designed for enthusiasts, students, educators, Makers, developers, and engineers who want to learn how drone systems work, build their own drones, experiment with the technology, modify it, and develop their own projects.

## Start with ESPFlight v1.0

The documented platform compatibility baseline is:

- **ESPFlight Firmware v1.0.0**
- **ESPFlight Hardware Reference v1.0**
- **ESPFlight Application v1.0.0**
- **ESPFlight Protocol (EFP)**

The firmware and hardware releases are separate from application distribution. Obtain the signed Android APK and checksum from the official Application release when both assets are available. Follow the build guide's installation and safety prerequisites; do not proceed to flight without validation.

For the shortest official path from hardware to first controlled flight, see:

**[Build ESPFlight v1.0](https://github.com/espflight/docs/blob/main/BUILD_V1.0.md)**

## What ESPFlight Provides

ESPFlight consists of:

* [Open-source flight firmware](https://github.com/espflight/firmware)
* [Open hardware reference designs](https://github.com/espflight/hardware)
* [ESPFlight Application](https://github.com/espflight/application) — proprietary companion app for configuration and control
* [Documentation and build guides](https://espflight.com/docs/)
The firmware, hardware and application are the three operational components; documentation is the fourth component and supports all three.

## Communication

ESPFlight Protocol (EFP) is the communication interface between the companion app and compatible flight firmware over local Wi-Fi. Its name is independent of internal compatibility values. Use a private, trusted network; the reference control and telemetry transport is not encrypted or authenticated against hostile clients on the same network. See the [documentation](https://espflight.com/docs/) for the integration requirements.

## Open by Design

ESPFlight is intended to be a foundation rather than a closed ecosystem.

You can study the platform, build the reference hardware, modify hardware designs, change or extend the firmware, experiment with different configurations, develop new features, and create your own projects around ESPFlight.

Subject to the applicable licenses, independent Makers, developers, engineers, teams, and businesses may also create their own kits and products based on ESPFlight and distribute or sell them under their own independent brands.

## Independent Products

ESPFlight is not a commercial drone kit brand and there is no official ESPFlight hardware kit that users are required to purchase.

Hardware published by ESPFlight is provided as a reference design.

Independent products based on ESPFlight should use their own names and branding and must not be presented as official ESPFlight products unless explicitly authorized.

## Project Philosophy

**Learn. Build. Fly.**

## Licensing

Different parts of ESPFlight use different licenses:

| Component                    | License                                      |
| ---------------------------- | -------------------------------------------- |
| ESPFlight Firmware           | MIT License                                  |
| ESPFlight Hardware Reference | CERN-OHL-P-2.0                               |
| ESPFlight Documentation      | CC BY 4.0                                    |
| ESPFlight Application        | Proprietary — All Rights Reserved            |
| ESPFlight Name & Logo        | All Rights Reserved — ESPFlight Brand Policy |

See [LICENSING_OVERVIEW.md](LICENSING_OVERVIEW.md) for details.

ESPFlight branding is separate from the open-source, open-hardware, and documentation licenses. See [BRAND_POLICY.md](BRAND_POLICY.md).

## Core Identity

The official identity, purpose, audience, and philosophy of ESPFlight are documented in:

[CORE_IDENTITY.md](CORE_IDENTITY.md)

## Website

[espflight.com](https://espflight.com)
