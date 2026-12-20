# 03 – CarPlay text-based agent interaction

Common rules: [common.md](common.md). Prerequisite: plan 02 verified.

## Objective

Enable trusted communication with the existing PodHead agent through the HTML system application.

## Scope

Extend the trusted HTML application with:

* Text input.
* Submission of user instructions.
* Display of agent responses.
* Existing conversation handling.

Reuse the existing BackHead agent loop, model communication, tools and conversation functionality.

Do not introduce a second agent harness.

Do not expose the trusted user communication interface to HeadPod.

## Research resources

Existing PodHead repository (https://github.com/esrla/PodHead). Inspect:

* Agent loop.
* Conversation management.
* User message handling.
* Model communication.
* Tool execution.
* Existing communication channels.

Prefer extending existing execution paths over creating parallel implementations.

## Acceptance criteria

* [ ] The user can submit text instructions through the trusted CarPlay application.
* [ ] Instructions reach the existing agent loop as trusted user messages.
* [ ] Agent responses are displayed.
* [ ] Existing tools are available.
* [ ] Existing conversation functionality is reused.
* [ ] HeadPod cannot submit messages through the trusted interface while impersonating the user.
* [ ] Existing communication channels remain operational.
* [ ] Relevant automated tests pass.

## Security requirements

* User authority must remain outside HeadPod.
* Agent-controlled content must not gain access to trusted input interfaces.
* Authentication or message provenance must not depend on agent-controlled code.
* The agent must not be able to assign the user role to its own messages.

## Completion gate

Verify that the user can communicate with the existing agent through the vehicle's display.

Perform deterministic security tests demonstrating that HeadPod cannot impersonate the user through the new interface.
