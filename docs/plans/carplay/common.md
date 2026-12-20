# CarPlay – Common Rules (apply to every plan)

## Architectural principles

### BackHead – trusted harness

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

### HeadPod – agent-controlled environment

HeadPod remains the agent's sandbox and provides freedom to:

* Execute arbitrary commands within the container.
* Install software and dependencies.
* Develop and execute applications.
* Create and modify HTML, CSS and JavaScript.
* Run application-specific backend services.
* Develop integrations with approved hardware.
* Maintain persistent application data.

Do not unnecessarily restrict agent autonomy inside HeadPod.

### Security boundary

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

## Mandatory implementation requirements

Follow all existing repository instructions and Mandatory Code Requirements.

### Minimize code

* Write the smallest correct implementation.
* Prefer existing functions, patterns and dependencies.
* Prefer direct implementation over unnecessary abstractions.
* Do not introduce wrappers, adapters, factories, services, interfaces or configuration layers unless technically necessary.
* Do not introduce speculative extensibility.
* Do not add functionality intended for later plans.
* Every added line must be necessary for the requested behaviour, compatibility or testing.

### Inspect before changing

Before implementation, identify:

* Relevant repository structure.
* Current execution path.
* Existing functionality that can be reused.
* Files directly involved.
* Existing tests.
* Public interfaces and affected callers.

Do not design a replacement architecture before understanding the existing implementation.

### Preserve existing behaviour

* Assume existing behaviour is intentional.
* Preserve existing interfaces, defaults and error handling.
* Do not refactor unrelated code.
* Do not fix unrelated defects.
* Do not silently remove functionality.
* Do not weaken security boundaries to simplify implementation.

### Tests are mandatory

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

### Repository management

* Use Git for version control.
* Do not create backup copies of source files.
* Keep each plan independently reviewable.
* Keep the diff limited to the requested plan.

## Implementation workflow

Implement only the explicitly requested plan.

Before modifying code:

1. Inspect the existing implementation.
2. Investigate relevant existing solutions.
3. Review the research resources listed in the plan.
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

Do not proceed automatically to subsequent plans.

Do not mark a plan as complete until its acceptance criteria have been verified.

Distinguish between:

* Implementation completed.
* Automated tests passed.
* Manual hardware verification pending.
* Acceptance criteria verified.

Do not claim that hardware functionality has been verified based solely on simulated tests.

## Target environment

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

## Research requirements

All resources in the plans are research leads. They are not:

* Mandatory dependencies.
* Approved architectural decisions.
* Verified compatibility guarantees.
* Proof that a particular implementation is safe.
* A restriction on investigating other solutions.

For every plan:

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
* Avoid dependencies intended only for later plans.

Do not assume that claims in forum posts, project descriptions or commercial documentation have been independently verified.

The agent is expected to actively investigate and resolve uncertainties where possible.

## Known technical uncertainties

* CarPlay compatibility between Raspberry Pi 4 and Mercedes MBUX.
* USB role switching.
* CarPlay authentication requirements.
* Power availability through the vehicle's USB port.
* Reliable startup and shutdown.
* Hardware-accelerated video encoding compatibility.
* Access to the vehicle's microphone.
* Access to vehicle voice activation controls.
* Audio routing through CarPlay.
* Secure rendering of agent-controlled applications.
* Selective USB access from rootless Podman.
* Availability of independently enforced read-only OBD hardware.

These are investigation targets, not reasons to implement speculative solutions in advance. Resolve each uncertainty when it becomes relevant to the current plan.

## Completion report

After each plan, report:

**Implementation**

* Requested plan.
* Existing functionality reused.
* Changes made.
* Files affected.
* Dependencies introduced.
* Significant technical decisions.

**Verification**

* Automated tests added or updated.
* Existing test results.
* New test results.
* Manual verification instructions.
* Actual manual verification results.
* Acceptance criteria satisfied.
* Acceptance criteria still pending.

**Security**

* Security implications.
* Changes to existing security boundaries.
* Potential regressions.
* Remaining risks and assumptions.

**Status** – choose one:

* Blocked.
* Implementation completed, verification pending.
* Partially verified.
* Completed and verified.

Stop after completing the requested plan. Wait for explicit instructions before proceeding.
