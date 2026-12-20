# PodHead CarPlay – Plan Index

## Objective

Extend PodHead to support CarPlay on Raspberry Pi 4, enabling trusted interaction with the existing agent harness and displaying applications independently developed by the agent inside HeadPod.

The long-term objective is a portable, self-extending infotainment platform that can be connected to different vehicles and adapted through natural language instructions.

The user should eventually be able to sit in the vehicle, communicate with PodHead through the vehicle's microphone and ask the agent to develop new applications, modify existing applications and integrate supported hardware without requiring an external computer or coding agent.

Preserve the existing PodHead architecture, agent harness and security model.

## Plans

Each plan is self-contained and is implemented, reviewed and verified in isolation. Read [common.md](common.md) before any plan.

Complete and verify each step before proceeding to the next.

* [ ] [01 – CarPlay initial (connectivity)](01-carplay-initial.md)
* [ ] [02 – CarPlay BackHead HTML app](02-carplay-backhead-html-app.md)
* [ ] [03 – CarPlay text-based agent interaction](03-carplay-text-interaction.md)
* [ ] [04 – CarPlay voice interaction](04-carplay-voice.md)
* [ ] [05 – CarPlay agent HTML apps](05-carplay-agent-html-apps.md)
* [ ] [06 – USB access](06-usb-access.md)
* [Future functionality (outside the MVP)](future.md)

## Starting an implementation session

Implement the plan in `docs/plans/carplay/01-carplay-initial.md`.

For subsequent sessions, name the next approved plan file. The coding agent must read [common.md](common.md) and that plan, inspect the current repository state, review previous implementation results and implement only the requested plan.

Do not restart the project or redesign previously verified functionality without a demonstrated technical requirement.

Update the checklist above only when all acceptance criteria of a plan have been verified.
