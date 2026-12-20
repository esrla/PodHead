# 02 – CarPlay BackHead HTML app

Common rules: [common.md](common.md). Prerequisite: plan 01 verified.

## Objective

Display a minimal HTML application managed by BackHead through the established CarPlay connection.

## Scope

Implement the minimum functionality required to:

* Render a local HTML page.
* Transfer rendered graphics to the vehicle.
* Receive touch input.
* Display and reopen the application.

The HTML page is a trusted system application managed outside HeadPod.

Do not integrate the agent loop yet.

Do not implement dynamic application discovery yet.

## Research resources

* OrangeCar (https://github.com/sbuysse/orangecar): Chromium-based rendering approach, video transport and touch input handling.
* Chromium (https://www.chromium.org/): potential HTML rendering engine.
* GStreamer (https://gstreamer.freedesktop.org/): potential video capture, encoding and streaming pipeline.
* FFmpeg (https://ffmpeg.org/): alternative video and audio processing.

Investigate Raspberry Pi 4 hardware-accelerated H.264 encoding and actual operating system support before selecting a rendering pipeline.

Reuse rendering functionality from plan 01 dependencies where available.

## Acceptance criteria

* [ ] A local HTML application is visible on the vehicle's infotainment screen.
* [ ] Touch input works.
* [ ] The application can be reopened after disconnecting and reconnecting.
* [ ] HTML content can be updated without modifying the CarPlay protocol implementation.
* [ ] Existing PodHead functionality remains operational.
* [ ] Relevant automated tests pass.

## Completion gate

Verify actual HTML rendering and touch interaction on the vehicle before proceeding.
