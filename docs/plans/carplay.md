PodHead CarPlay – Implementation Plan

1. Objective

Extend PodHead to support CarPlay on Raspberry Pi 4, enabling trusted interaction with the existing agent harness and displaying applications independently developed by the agent inside HeadPod.

The long-term objective is a portable, self-extending infotainment platform that can be connected to different vehicles and adapted through natural language instructions.

The user should eventually be able to sit in the vehicle, communicate with PodHead through the vehicle’s microphone and ask the agent to develop new applications, modify existing applications and integrate supported hardware without requiring an external computer or coding agent.

Preserve the existing PodHead architecture, agent harness and security model.

2. Architectural principles

BackHead – trusted harness

BackHead remains outside the container and is responsible for:

* Agent loop.
* Model communication.
* Secrets and credentials.
* Trusted user communication.
* Existing tools.
* CarPlay communication.
* Application discovery and presentation.
* Trusted system applications.

BackHead must remain small and deterministic wherever possible.

HeadPod – agent-controlled environment

HeadPod remains the agent’s sandbox and provides freedom to:

* Execute arbitrary commands within the container.
* Install software and dependencies.
* Develop and execute applications.
* Create and modify HTML, CSS and JavaScript.
* Run application-specific backend services.
* Develop integrations with approved hardware.
* Maintain persistent application data.

Do not unnecessarily restrict agent autonomy inside HeadPod.

Security boundary

The agent must not be able to:

* Access BackHead secrets.
* Modify BackHead.
* Modify the trusted user communication channel.
* Impersonate the user by submitting messages with the user role.
* Modify trusted system applications.
* Access unauthorized host files or hardware.
* Circumvent the container boundary through agent-controlled files or applications.

Treat all content generated inside HeadPod as untrusted when processed outside the container.

Do not rely on the LLM following security instructions. Security boundaries must be enforced deterministically.

3. Mandatory implementation requirements

Follow all existing repository instructions and Mandatory Code Requirements.

Minimize code

* Write the smallest correct implementation.
* Prefer existing functions, patterns and dependencies.
* Prefer direct implementation over unnecessary abstractions.
* Do not introduce wrappers, adapters, factories, services, interfaces or configuration layers unless technically necessary.
* Do not introduce speculative extensibility.
* Do not add functionality intended for later steps.
* Every added line must be necessary for the requested behaviour, compatibility or testing.

Inspect before changing

Before implementation, identify:

* Relevant repository structure.
* Current execution path.
* Existing functionality that can be reused.
* Files directly involved.
* Existing tests.
* Public interfaces and affected callers.

Do not design a replacement architecture before understanding the existing implementation.

Preserve existing behaviour

* Assume existing behaviour is intentional.
* Preserve existing interfaces, defaults and error handling.
* Do not refactor unrelated code.
* Do not fix unrelated defects.
* Do not silently remove functionality.
* Do not weaken security boundaries to simplify implementation.

Tests are mandatory

Every functional change must have focused test coverage.

Tests must:

* Exercise the actual changed execution path.
* Verify observable behaviour.
* Include relevant failure cases.
* Fail without the required production-code change where practical.
* Pass after implementation.
* Preserve existing test coverage.

Run all relevant existing tests.

Do not weaken, delete or skip tests merely to make the implementation pass.

Repository management

* Use Git for version control.
* Do not create backup copies of source files.
* Keep each implementation step independently reviewable.
* Keep the diff limited to the requested step.

4. Implementation workflow

Implement only the explicitly requested step.

Before modifying code:

1. Inspect the existing implementation.
2. Investigate relevant existing solutions.
3. Review the research resources listed in this document.
4. Search for additional and potentially better alternatives.
5. Explain significant technical decisions, dependencies and limitations.
6. Identify potential security implications and regressions.

If the proposed solution requires significant architectural changes, weakened security boundaries or changes outside the requested scope, explain the proposal and wait for explicit approval before implementation.

After implementation:

1. Run relevant automated tests.
2. Document installation and configuration requirements.
3. Document manual verification procedures.
4. Report remaining limitations.
5. Review the final diff for unnecessary code.
6. Stop and wait for the next instruction.

Do not proceed automatically to subsequent steps.

Do not mark a step as complete until its acceptance criteria have been verified.

Distinguish between:

* Implementation completed.
* Automated tests passed.
* Manual hardware verification pending.
* Acceptance criteria verified.

Do not claim that hardware functionality has been verified based solely on simulated tests.

5. Target environment

Primary development and verification environment:

* Raspberry Pi 4.
* Linux.
* Existing PodHead installation.
* Existing Podman environment.
* Mercedes EQC with MBUX.
* Wired CarPlay connection.
* Existing local llama.cpp installation.
* Existing local Gemma E2B model.
* Azure AI Foundry as a potential remote model provider.
* Existing Tailscale connectivity.

Inspect the actual environment before making assumptions about installed software, operating system versions, hardware configuration or available resources.

The implementation should not unnecessarily depend on Mercedes-specific functionality.

6. Progress

* [ ]	Step 1 – CarPlay connectivity
* [ ]	Step 2 – First HTML application
* [ ]	Step 3 – Text-based agent interaction
* [ ]	Step 4 – Voice interaction
* [ ]	Step 5 – Agent-developed applications
* [ ]	Step 6 – USB access

Complete and verify each step before proceeding to the next.

⸻

Step 1 – CarPlay connectivity

Objective

Extend PodHead so that Raspberry Pi 4 is recognized as a CarPlay device by a compatible vehicle infotainment system.

This is the first technical feasibility milestone.

Scope

Investigate and implement the minimum functionality required for:

* USB connectivity between Raspberry Pi and the vehicle.
* USB device or gadget mode.
* Required USB role switching.
* CarPlay device identification.
* Required session establishment and authentication.
* Repeatable connection establishment.

Reuse existing CarPlay implementations wherever practical.

The CarPlay integration belongs to the trusted host environment, not HeadPod.

Do not implement application rendering, agent interaction, voice interaction or OBD integration beyond what is strictly necessary to establish and verify connectivity.

Research resources

The following resources were identified during preliminary research. They are starting points, not mandatory dependencies.

OrangeCar

https://github.com/sbuysse/orangecar

https://github.com/sbuysse/orangecar/blob/main/carplay/README.md

A particularly relevant project because it reportedly implements CarPlay on Linux and uses a web-based frontend.

Investigate:

* USB communication.
* iAP2 implementation.
* CarPlay session establishment.
* Authentication requirements.
* USB role switching.
* Hardware-specific dependencies.
* Portability from Orange Pi to Raspberry Pi 4.
* Licensing and reusable components.

Pi2Carplay

https://github.com/Fotsbeats/Pi2Carplay

A Raspberry Pi-based alternative to commercial CarPlay AI Boxes.

Investigate:

* Raspberry Pi 4 compatibility.
* Raspberry Pi 5-specific dependencies.
* Android dependencies.
* Proprietary SDK or binary dependencies.
* USB gadget configuration.
* Reusable CarPlay components.

Raspberry Pi documentation

https://www.raspberrypi.com/documentation/

Investigate:

* Raspberry Pi 4 USB OTG support.
* USB device mode.
* USB-C data connectivity.
* Power requirements.
* Simultaneous power and USB communication.

Linux USB gadget documentation

https://docs.kernel.org/usb/gadget_configfs.html

Investigate existing Linux mechanisms for configuring USB devices.

Commercial reference implementations

https://www.carlinkit.com/

Commercial CarPlay AI Boxes demonstrate the general concept of displaying independently generated applications through a vehicle’s CarPlay interface.

Use these as feasibility references, not mandatory dependencies.

Acceptance criteria

* [ ]	Raspberry Pi 4 connects to the vehicle through USB.
* [ ]	MBUX recognizes Raspberry Pi as a CarPlay device.
* [ ]	Required connection establishment succeeds.
* [ ]	The connection can be established repeatedly.
* [ ]	Installation and configuration are documented.
* [ ]	Power requirements and limitations are documented.
* [ ]	Existing PodHead functionality remains operational.
* [ ]	Relevant automated tests pass.

Completion gate

Physical verification on Raspberry Pi 4 and MBUX is required before proceeding to Step 2.

If CarPlay authentication, USB role switching or hardware compatibility prevents completion, document the blocker and investigate alternatives before proposing additional functionality.

⸻

Step 2 – First HTML application

Objective

Display a minimal HTML application managed by BackHead through the established CarPlay connection.

Scope

Implement the minimum functionality required to:

* Render a local HTML page.
* Transfer rendered graphics to the vehicle.
* Receive touch input.
* Display and reopen the application.

The HTML page is a trusted system application managed outside HeadPod.

Do not integrate the agent loop yet.

Do not implement dynamic application discovery yet.

Research resources

OrangeCar

https://github.com/sbuysse/orangecar

Investigate its reported Chromium-based rendering approach, video transport and touch input handling.

Chromium

https://www.chromium.org/

Potential HTML rendering engine.

GStreamer

https://gstreamer.freedesktop.org/

Potential video capture, encoding and streaming pipeline.

FFmpeg

https://ffmpeg.org/

Alternative video and audio processing capabilities.

Investigate Raspberry Pi 4 hardware-accelerated H.264 encoding and actual operating system support before selecting a rendering pipeline.

Reuse rendering functionality from Step 1 dependencies where available.

Acceptance criteria

* [ ]	A local HTML application is visible on the vehicle’s infotainment screen.
* [ ]	Touch input works.
* [ ]	The application can be reopened after disconnecting and reconnecting.
* [ ]	HTML content can be updated without modifying the CarPlay protocol implementation.
* [ ]	Existing PodHead functionality remains operational.
* [ ]	Relevant automated tests pass.

Completion gate

Verify actual HTML rendering and touch interaction on the vehicle before proceeding.

⸻

Step 3 – Text-based agent interaction

Objective

Enable trusted communication with the existing PodHead agent through the HTML system application.

Scope

Extend the trusted HTML application with:

* Text input.
* Submission of user instructions.
* Display of agent responses.
* Existing conversation handling.

Reuse the existing BackHead agent loop, model communication, tools and conversation functionality.

Do not introduce a second agent harness.

Do not expose the trusted user communication interface to HeadPod.

Research resources

Existing PodHead repository

https://github.com/esrla/PodHead

Inspect the existing implementation of:

* Agent loop.
* Conversation management.
* User message handling.
* Model communication.
* Tool execution.
* Existing communication channels.

Prefer extending existing execution paths over creating parallel implementations.

Acceptance criteria

* [ ]	The user can submit text instructions through the trusted CarPlay application.
* [ ]	Instructions reach the existing agent loop as trusted user messages.
* [ ]	Agent responses are displayed.
* [ ]	Existing tools are available.
* [ ]	Existing conversation functionality is reused.
* [ ]	HeadPod cannot submit messages through the trusted interface while impersonating the user.
* [ ]	Existing communication channels remain operational.
* [ ]	Relevant automated tests pass.

Security requirements

* User authority must remain outside HeadPod.
* Agent-controlled content must not gain access to trusted input interfaces.
* Authentication or message provenance must not depend on agent-controlled code.
* The agent must not be able to assign the user role to its own messages.

Completion gate

Verify that the user can communicate with the existing agent through the vehicle’s display.

Perform deterministic security tests demonstrating that HeadPod cannot impersonate the user through the new interface.

⸻

Step 4 – Voice interaction

Objective

Enable natural spoken interaction with PodHead through the vehicle’s microphone and speakers.

Scope

Implement:

* Microphone audio capture.
* Speech-to-text.
* Submission of transcribed user instructions to the existing agent loop.
* Text-to-speech.
* Audio playback through the vehicle.

Investigate whether the vehicle’s physical voice activation button can be used.

Keep the trusted voice channel outside HeadPod.

Reuse the existing text-based interaction from Step 3.

Research resources

OrangeCar

https://github.com/sbuysse/orangecar

Investigate:

* CarPlay microphone access.
* Audio transport.
* Audio playback.
* Vehicle input events.
* Voice activation events.

whisper.cpp

https://github.com/ggml-org/whisper.cpp

Potential local speech-to-text implementation.

Piper

https://github.com/OHF-Voice/piper1-gpl

Potential local text-to-speech implementation.

Azure Speech

https://learn.microsoft.com/en-us/azure/ai-services/speech-service/

Potential cloud-based speech recognition and synthesis.

Azure AI Foundry

https://learn.microsoft.com/en-us/azure/ai-foundry/

Investigate relevant speech and conversational model capabilities.

Evaluate local and remote alternatives based on:

* Raspberry Pi 4 compatibility.
* Latency.
* CPU and memory consumption.
* Norwegian language support.
* Conversational quality.
* Authentication requirements.
* Offline functionality.

Do not assume that a particular speech provider is required.

Acceptance criteria

* [ ]	Audio can be captured from the vehicle’s microphone.
* [ ]	Speech is converted into text.
* [ ]	Transcribed instructions reach the existing agent loop.
* [ ]	Agent responses can be played through the vehicle’s speakers.
* [ ]	Voice and text interaction reuse the same agent functionality.
* [ ]	Secrets remain outside HeadPod.
* [ ]	Agent-controlled applications cannot directly submit synthetic user instructions through the trusted voice interface.
* [ ]	Agent-generated audio cannot automatically authorize privileged actions.
* [ ]	Existing text interaction remains operational.
* [ ]	Relevant automated tests pass.

Security considerations

Audio is not inherently proof of user identity.

Investigate and mitigate:

* Agent-generated speech captured by the microphone.
* Replay attacks.
* Synthetic input events.
* Unintended microphone activation.
* Instructions originating from passengers or external audio.

Document remaining limitations rather than claiming that microphone access alone authenticates the user.

Completion gate

Verify spoken interaction using the actual vehicle microphone and speakers.

⸻

Step 5 – Agent-developed applications

Objective

Allow the agent to independently develop applications that become available in CarPlay without modifying BackHead.

Application directory

Create a dedicated directory inside the persistent HeadPod workspace:

carplayapps/

Each HTML file directly inside this directory represents one application.

Example:

* carplayapps/Dashboard.html
* carplayapps/Battery.html
* carplayapps/Charging.html
* carplayapps/TripHistory.html

The agent may freely create, modify, rename and delete these files using existing tools.

Deterministic application discovery

BackHead shall deterministically discover HTML files in carplayapps/ and expose them as individual applications in the CarPlay application launcher.

Expected behaviour:

Filesystem operation	Application behaviour
Create HTML file	New application becomes available
Modify HTML file	Application content is updated
Rename HTML file	Application name changes
Delete HTML file	Application is removed

Use the filename as the initial application name.

Do not introduce an application registration tool.

Do not require an application manifest unless technically necessary.

Do not involve the LLM in application discovery or registration.

Trusted system applications

The trusted PodHead communication application remains managed by BackHead.

Agent-developed applications must not be able to:

* Replace trusted system applications.
* Modify the application launcher.
* Modify trusted user communication.
* Access BackHead credentials.
* Impersonate the user.
* Gain privileged host access.

The application launcher is deterministic and outside the agent’s control.

The vehicle may recognize the entire Raspberry Pi as one CarPlay device. Individual applications can be implemented as views within the Pi-generated interface rather than separately registered Apple CarPlay applications.

Application capabilities

Agent-developed applications should support:

* HTML.
* CSS.
* JavaScript.
* Interactive components.
* Application-specific data.
* Communication with authorized services inside HeadPod.

Preserve the agent’s ability to develop and execute application-specific backend software inside the container.

Research resources

Podman

https://docs.podman.io/

Investigate:

* Container isolation.
* Persistent storage.
* Networking.
* Application hosting.
* Controlled communication between host and container.

Browser isolation

https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe

https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP

Investigate appropriate browser isolation mechanisms.

An iframe alone must not be assumed to provide sufficient security.

Consider separate origins, browser sandboxing, network restrictions and process isolation where required.

Security requirements

Treat agent-generated HTML, JavaScript, filenames and filesystem content as untrusted.

Ensure that:

* File discovery respects the container boundary.
* Symbolic links and path traversal cannot expose host files.
* Agent-controlled content cannot access privileged host interfaces.
* Application rendering cannot access BackHead secrets.
* Agent-controlled applications cannot submit trusted user messages.
* Application discovery does not reintroduce vulnerabilities addressed by the PodHead security review.

Prefer serving application content from inside the container rather than performing unrestricted host-side file operations on agent-controlled paths.

Acceptance criteria

* [ ]	The persistent carplayapps/ directory exists.
* [ ]	Creating an HTML file creates an available application.
* [ ]	Modifying an HTML file updates the application.
* [ ]	Renaming an HTML file renames the application.
* [ ]	Deleting an HTML file removes the application.
* [ ]	Application discovery is deterministic.
* [ ]	No additional agent registration tool is required.
* [ ]	HTML, CSS and JavaScript are supported.
* [ ]	Applications can be selected through the CarPlay interface.
* [ ]	The trusted PodHead communication application remains available.
* [ ]	Agent-developed applications cannot replace trusted applications.
* [ ]	Agent-developed applications cannot access BackHead secrets or trusted user-input interfaces.
* [ ]	Relevant automated tests pass.

Completion gate

Using the trusted PodHead application, instruct the agent to create a new HTML application.

Verify that the application becomes available in CarPlay without modifying BackHead or manually registering the application.

Repeat the verification for modification, renaming and deletion.

⸻

Step 6 – USB access

Objective

Allow HeadPod to communicate with explicitly approved USB devices so that the agent can independently develop integrations with connected hardware.

Scope

Provide controlled access to selected USB devices.

The agent should be able to:

* Discover approved devices.
* Inspect device capabilities.
* Install required userspace libraries.
* Develop communication software.
* Execute integrations inside HeadPod.

Do not implement vehicle-specific OBD parsers as part of this step.

Do not provide unrestricted access to all host USB devices.

Research resources

Podman

https://docs.podman.io/

Investigate:

* Selective device exposure.
* Rootless device access.
* Device permissions.
* Container capabilities.
* Persistent device configuration.

Linux USB gadget documentation

https://docs.kernel.org/usb/gadget_configfs.html

libusb

https://libusb.info/

PyUSB

https://github.com/pyusb/pyusb

Investigate existing userspace USB communication mechanisms before implementing custom interfaces.

Security requirements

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

Acceptance criteria

* [ ]	Explicitly approved USB devices are accessible from HeadPod.
* [ ]	The agent can develop and execute software communicating with approved devices.
* [ ]	Unapproved devices remain inaccessible.
* [ ]	Device access does not expose host secrets or privileged host interfaces.
* [ ]	The existing container security boundary is preserved.
* [ ]	Vehicle diagnostic hardware is not exposed without independently enforced safety restrictions.
* [ ]	Relevant automated tests pass.

Completion gate

Verify communication with a non-safety-critical USB test device before connecting vehicle diagnostic hardware.

Document remaining hardware and security requirements.

⸻

7. Future agent-developed functionality

The following functionality is outside the six-step MVP.

Do not implement these features prematurely.

Once the platform is operational, the objective is to let the agent develop as much of this functionality as possible inside HeadPod.

Vehicle diagnostics and OBD

Potential functionality:

* Vehicle identification.
* Vehicle-specific parsers.
* Automatic adaptation to new vehicles.
* Battery voltage.
* Battery current.
* Net high-voltage battery power.
* State of charge.
* Battery temperature.
* Vehicle speed.
* Energy consumption.
* Regeneration.
* Trip history.

Net high-voltage battery power should represent actual power entering or leaving the battery, including propulsion, heating and auxiliary consumption.

It can potentially be obtained directly from the battery management system or calculated from battery voltage and signed battery current.

Do not confuse net battery power with motor power, requested propulsion power or maximum available regeneration power.

Research resources

* python-can: https://github.com/hardbyte/python-can
* python-OBD: https://github.com/brendan-w/python-OBD
* udsoncan: https://github.com/pylessard/python-udsoncan
* python-doipclient: https://github.com/jacobschaer/python-doipclient
* Mercedes-Benz odxtools: https://github.com/mercedes-benz/odxtools
* Mercedes Hacking Documentation: https://github.com/rnd-ash/mercedes-hacking-docs
* ABRP EV OBD PIDs: https://github.com/iternio/ev-obd-pids
* CANable: https://canable.io/
* CANtact: https://cantact.io/
* PEAK-System: https://www.peak-system.com/
* Car Scanner: https://www.carscanner.info/

Mercedes-specific research

* Mercedes EQC control and display concept: https://emdi.app/zh-tw/documents/sn0800p000105h
* Mercedes EQC/EQV diagnostic application research: https://www.youtube.com/watch?v=kFTrMMns4Cg
* Mercedes EQC coding discussion: https://www.digital-eliteboard.com/threads/dts-monaco-codierungen-eqc-etc.538947/

Vehicle-specific compatibility and signal definitions must be verified.

No specific OBD adapter has yet been confirmed to satisfy all required hardware-enforced safety properties.

Spotify

Prefer existing Spotify clients over developing custom Spotify authentication and playback functionality.

Potentially expose Spotify as a separate trusted system application.

Investigate standard media-control interfaces that allow agent-developed applications to control playback without accessing Spotify credentials.

Research resources

* Raspotify: https://github.com/dtcooper/raspotify
* librespot: https://github.com/librespot-org/librespot
* spotifyd: https://github.com/Spotifyd/spotifyd
* MPRIS: https://specifications.freedesktop.org/mpris-spec/latest/

Investigate:

* Spotify Connect.
* Media playback.
* Metadata.
* Play/pause and track selection.
* MPRIS support.
* Audio routing through CarPlay.
* Authentication requirements.

Do not expose Spotify credentials to HeadPod merely to simplify implementation.

Local AI and remote models

Reuse existing model infrastructure where practical.

Research resources

* llama.cpp: https://github.com/ggml-org/llama.cpp
* Azure AI Foundry: https://learn.microsoft.com/en-us/azure/ai-foundry/

The existing local Gemma E2B model may be useful for lightweight tasks.

More demanding coding and research tasks may require remote models.

Model communication and credentials remain managed by BackHead.

Connectivity and remote administration

Potential functionality:

* Automatic connection to the user’s mobile hotspot.
* Offline operation.
* Remote administration.
* Secure access from mobile devices and computers.
* Automatic startup.
* Recovery after unexpected power loss.

Research resources

* Raspberry Pi documentation: https://www.raspberrypi.com/documentation/
* Tailscale: https://tailscale.com/kb/

Preserve existing connectivity and remote administration configurations where practical.

Original Mercedes instrument cluster

Research into the original Mercedes instrument cluster is a separate future investigation.

The CarPlay platform must not depend on modifying original vehicle firmware.

Potential future research:

* IC213 instrument controller.
* Existing instrument themes.
* Variant coding.
* UI datasets.
* Firmware structure.
* Graphical resources.
* Digital signatures.
* Existing numerical power-display components.

Research resources

* CaesarSuite: https://github.com/jglim/CaesarSuite
* CaesarSuite firmware discussion: https://github.com/jglim/CaesarSuite/issues/62
* MBTools firmware search: https://mbtools.com/firmware
* Ghidra: https://github.com/NationalSecurityAgency/ghidra
* IC213 Supersport discussion: https://autogmt.com/threads/w205-ic213-supersport.3622/
* IC213 theme activation: https://www.motor-talk.de/blogs/v6/amg-supersport-design-in-fast-allen-ic213-205-253-mopf-213-257-222-217-mopf-t7101914.html
* IC213 bench flashing discussion: https://mhhauto.com/Thread-Flash-IC213-on-desk
* IC213 reverse engineering discussion: https://www.smartland.am/threads/6913/
* Mercedes firmware security research: https://securelist.com/mercedes-benz-head-unit-security-research/115218/
* ABRITES Dashboard Configurator: https://shop-nodes.abrites.com/features/mercedes-benz-dashboard-configurator

Modification of original vehicle firmware is explicitly outside the MVP.

Do not perform firmware experiments on the vehicle as part of this plan.

⸻

8. Research requirements

All resources in this document are research leads.

They are not:

* Mandatory dependencies.
* Approved architectural decisions.
* Verified compatibility guarantees.
* Proof that a particular implementation is safe.
* A restriction on investigating other solutions.

For every implementation step:

* Inspect the existing PodHead implementation first.
* Investigate relevant existing solutions before writing new code.
* Search beyond the listed resources.
* Verify current project availability and implementation details.
* Verify Raspberry Pi 4 and ARM64 compatibility.
* Investigate licensing and proprietary dependencies.
* Prefer proven, minimal implementations.
* Distinguish documented capabilities from assumptions.
* Identify technical blockers.
* Explain significant decisions.
* Avoid dependencies intended only for future steps.

Do not assume that claims in forum posts, project descriptions or commercial documentation have been independently verified.

The agent is expected to actively investigate and resolve uncertainties where possible.

9. Known technical uncertainties

The following issues have not yet been resolved:

* CarPlay compatibility between Raspberry Pi 4 and Mercedes MBUX.
* USB role switching.
* CarPlay authentication requirements.
* Power availability through the vehicle’s USB port.
* Reliable startup and shutdown.
* Hardware-accelerated video encoding compatibility.
* Access to the vehicle’s microphone.
* Access to vehicle voice activation controls.
* Audio routing through CarPlay.
* Secure rendering of agent-controlled applications.
* Selective USB access from rootless Podman.
* Availability of independently enforced read-only OBD hardware.

These are investigation targets, not reasons to implement speculative solutions in advance.

Resolve each uncertainty when it becomes relevant to the current implementation step.

10. Step completion report

After each implementation step, report:

Implementation

* Requested step.
* Existing functionality reused.
* Changes made.
* Files affected.
* Dependencies introduced.
* Significant technical decisions.

Verification

* Automated tests added or updated.
* Existing test results.
* New test results.
* Manual verification instructions.
* Actual manual verification results.
* Acceptance criteria satisfied.
* Acceptance criteria still pending.

Security

* Security implications.
* Changes to existing security boundaries.
* Potential regressions.
* Remaining risks and assumptions.

Status

Choose the applicable status:

* Blocked.
* Implementation completed, verification pending.
* Partially verified.
* Completed and verified.

Update the progress checklist only when all acceptance criteria for the step have been verified.

Stop after completing the requested step.

Wait for explicit instructions before proceeding.

11. Starting an implementation session

The user should be able to start a new coding agent session with a simple instruction:

Implement Step 1 in plans/carplay.md.

For subsequent sessions:

Implement the next approved step in plans/carplay.md.

The coding agent must read this document, inspect the current repository state, review previous implementation results and implement only the requested step.

Do not restart the project or redesign previously verified functionality without a demonstrated technical requirement.