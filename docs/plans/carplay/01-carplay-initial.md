# 01 – CarPlay initial (connectivity)

Common rules: [common.md](common.md)

## Objective

Extend PodHead so that Raspberry Pi 4 is recognized as a CarPlay device by a compatible vehicle infotainment system.

This is the first technical feasibility milestone.

## Scope

Investigate and implement the minimum functionality required for:

* USB connectivity between Raspberry Pi and the vehicle.
* USB device or gadget mode.
* Required USB role switching.
* CarPlay device identification.
* Required session establishment and authentication.
* Repeatable connection establishment.

Reuse existing CarPlay implementations wherever practical (as inspiration; do not copy projects wholesale).

The CarPlay integration belongs to the trusted host environment, not HeadPod.

Do not implement application rendering, agent interaction, voice interaction or OBD integration beyond what is strictly necessary to establish and verify connectivity.

## Research resources

### OrangeCar

https://github.com/sbuysse/orangecar

https://github.com/sbuysse/orangecar/blob/main/carplay/README.md

Reportedly implements CarPlay on Linux and uses a web-based frontend. Investigate:

* USB communication.
* iAP2 implementation.
* CarPlay session establishment.
* Authentication requirements.
* USB role switching.
* Hardware-specific dependencies.
* Portability from Orange Pi to Raspberry Pi 4.
* Licensing and reusable components.

### Pi2Carplay

https://github.com/Fotsbeats/Pi2Carplay

A Raspberry Pi-based alternative to commercial CarPlay AI Boxes. Investigate:

* Raspberry Pi 4 compatibility.
* Raspberry Pi 5-specific dependencies.
* Android dependencies.
* Proprietary SDK or binary dependencies.
* USB gadget configuration.
* Reusable CarPlay components.

### Raspberry Pi documentation

https://www.raspberrypi.com/documentation/

* Raspberry Pi 4 USB OTG support.
* USB device mode.
* USB-C data connectivity.
* Power requirements.
* Simultaneous power and USB communication.

### Linux USB gadget documentation

https://docs.kernel.org/usb/gadget_configfs.html

### Commercial reference implementations

https://www.carlinkit.com/

Feasibility references, not mandatory dependencies.

## Suggested sub-split

* **1A – Gadget enumeration and logging:** configfs gadget, car enumerates the device, log the car's USB requests (including the role-switch request). Low risk; shows whether the car reacts at all.
* **1B – Role switch, iAP2 and session:** depends on findings from 1A (Pi 4 DWC2 host mode and power are uncertain).

## Acceptance criteria

* [ ] Raspberry Pi 4 connects to the vehicle through USB.
* [ ] MBUX recognizes Raspberry Pi as a CarPlay device.
* [ ] Required connection establishment succeeds.
* [ ] The connection can be established repeatedly.
* [ ] Installation and configuration are documented.
* [ ] Power requirements and limitations are documented.
* [ ] Existing PodHead functionality remains operational.
* [ ] Relevant automated tests pass.

## Completion gate

Physical verification on Raspberry Pi 4 and MBUX is required before proceeding to plan 02.

If CarPlay authentication, USB role switching or hardware compatibility prevents completion, document the blocker and investigate alternatives before proposing additional functionality.
