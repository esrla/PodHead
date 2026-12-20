# 06 – USB access

Common rules: [common.md](common.md). Prerequisite: plan 05 verified.

## Objective

Allow HeadPod to communicate with explicitly approved USB devices so that the agent can independently develop integrations with connected hardware.

## Scope

Provide controlled access to selected USB devices.

The agent should be able to:

* Discover approved devices.
* Inspect device capabilities.
* Install required userspace libraries.
* Develop communication software.
* Execute integrations inside HeadPod.

Do not implement vehicle-specific OBD parsers as part of this plan.

Do not provide unrestricted access to all host USB devices.

## Research resources

* Podman (https://docs.podman.io/): selective device exposure, rootless device access, device permissions, container capabilities, persistent device configuration.
* Linux USB gadget documentation: https://docs.kernel.org/usb/gadget_configfs.html
* libusb: https://libusb.info/
* PyUSB: https://github.com/pyusb/pyusb

Investigate existing userspace USB communication mechanisms before implementing custom interfaces.

## Security requirements

USB access must not expose:

* BackHead.
* Host secrets.
* Host storage devices.
* Privileged host interfaces.
* Unapproved USB devices.
* The trusted CarPlay communication interface.

Do not assume that mounting a USB device as read-only prevents USB write operations.

For vehicle diagnostic hardware, read-only restrictions must be enforced independently of agent-controlled software.

Distinguish between:

* Physically passive CAN receivers that cannot transmit.
* Independently enforced diagnostic filters that permit approved read requests.
* Ordinary diagnostic adapters with software-controlled read-only modes.

Software-controlled restrictions that the agent can disable are not sufficient.

Active diagnostic read requests still transmit data to the vehicle. Any independent diagnostic filter must therefore restrict permitted operations and communication rates.

## Acceptance criteria

* [ ] Explicitly approved USB devices are accessible from HeadPod.
* [ ] The agent can develop and execute software communicating with approved devices.
* [ ] Unapproved devices remain inaccessible.
* [ ] Device access does not expose host secrets or privileged host interfaces.
* [ ] The existing container security boundary is preserved.
* [ ] Vehicle diagnostic hardware is not exposed without independently enforced safety restrictions.
* [ ] Relevant automated tests pass.

## Completion gate

Verify communication with a non-safety-critical USB test device before connecting vehicle diagnostic hardware.

Document remaining hardware and security requirements.
