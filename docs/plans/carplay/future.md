# Future agent-developed functionality (outside the MVP)

Common rules: [common.md](common.md).

Do not implement these features prematurely. Once the platform is operational, the objective is to let the agent develop as much of this functionality as possible inside HeadPod. Each area should become its own plan file when it is approved.

## Vehicle diagnostics and OBD

Potential functionality: vehicle identification, vehicle-specific parsers, automatic adaptation to new vehicles, battery voltage, battery current, net high-voltage battery power, state of charge, battery temperature, vehicle speed, energy consumption, regeneration, trip history.

Net high-voltage battery power should represent actual power entering or leaving the battery, including propulsion, heating and auxiliary consumption. It can potentially be obtained directly from the battery management system or calculated from battery voltage and signed battery current. Do not confuse net battery power with motor power, requested propulsion power or maximum available regeneration power.

Research resources:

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

Mercedes-specific research:

* EQC control and display concept: https://emdi.app/zh-tw/documents/sn0800p000105h
* EQC/EQV diagnostic application research: https://www.youtube.com/watch?v=kFTrMMns4Cg
* EQC coding discussion: https://www.digital-eliteboard.com/threads/dts-monaco-codierungen-eqc-etc.538947/

Vehicle-specific compatibility and signal definitions must be verified. No specific OBD adapter has yet been confirmed to satisfy all required hardware-enforced safety properties.

## Spotify

Prefer existing Spotify clients over developing custom Spotify authentication and playback functionality. Potentially expose Spotify as a separate trusted system application. Investigate standard media-control interfaces that allow agent-developed applications to control playback without accessing Spotify credentials.

Research resources:

* Raspotify: https://github.com/dtcooper/raspotify
* librespot: https://github.com/librespot-org/librespot
* spotifyd: https://github.com/Spotifyd/spotifyd
* MPRIS: https://specifications.freedesktop.org/mpris-spec/latest/

Investigate: Spotify Connect, media playback, metadata, play/pause and track selection, MPRIS support, audio routing through CarPlay, authentication requirements.

Do not expose Spotify credentials to HeadPod merely to simplify implementation.

## Local AI and remote models

Reuse existing model infrastructure where practical.

* llama.cpp: https://github.com/ggml-org/llama.cpp
* Azure AI Foundry: https://learn.microsoft.com/en-us/azure/ai-foundry/

The existing local Gemma E2B model may be useful for lightweight tasks. More demanding coding and research tasks may require remote models. Model communication and credentials remain managed by BackHead.

## Connectivity and remote administration

Potential functionality: automatic connection to the user's mobile hotspot, offline operation, remote administration, secure access from mobile devices and computers, automatic startup, recovery after unexpected power loss.

* Raspberry Pi documentation: https://www.raspberrypi.com/documentation/
* Tailscale: https://tailscale.com/kb/

Preserve existing connectivity and remote administration configurations where practical.

## Original Mercedes instrument cluster

Separate future investigation. The CarPlay platform must not depend on modifying original vehicle firmware.

Potential research: IC213 instrument controller, existing instrument themes, variant coding, UI datasets, firmware structure, graphical resources, digital signatures, existing numerical power-display components.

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

Modification of original vehicle firmware is explicitly outside the MVP. Do not perform firmware experiments on the vehicle as part of this plan.
