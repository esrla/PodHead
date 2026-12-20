# 05 – CarPlay agent HTML apps

Common rules: [common.md](common.md). Prerequisite: plan 03 verified (plan 04 not required).

## Objective

Allow the agent to independently develop applications that become available in CarPlay without modifying BackHead.

## Application directory

Create a dedicated directory inside the persistent HeadPod workspace:

`carplayapps/`

Each HTML file directly inside this directory represents one application.

* `carplayapps/Dashboard.html`
* `carplayapps/Battery.html`
* `carplayapps/Charging.html`
* `carplayapps/TripHistory.html`

The agent may freely create, modify, rename and delete these files using existing tools.

## Deterministic application discovery

BackHead shall deterministically discover HTML files in `carplayapps/` and expose them as individual applications in the CarPlay application launcher.

| Filesystem operation | Application behaviour |
|---|---|
| Create HTML file | New application becomes available |
| Modify HTML file | Application content is updated |
| Rename HTML file | Application name changes |
| Delete HTML file | Application is removed |

Use the filename as the initial application name.

Do not introduce an application registration tool.

Do not require an application manifest unless technically necessary.

Do not involve the LLM in application discovery or registration.

## Trusted system applications

The trusted PodHead communication application remains managed by BackHead.

Agent-developed applications must not be able to:

* Replace trusted system applications.
* Modify the application launcher.
* Modify trusted user communication.
* Access BackHead credentials.
* Impersonate the user.
* Gain privileged host access.

The application launcher is deterministic and outside the agent's control.

The vehicle may recognize the entire Raspberry Pi as one CarPlay device. Individual applications can be implemented as views within the Pi-generated interface rather than separately registered Apple CarPlay applications.

## Application capabilities

Agent-developed applications should support:

* HTML.
* CSS.
* JavaScript.
* Interactive components.
* Application-specific data.
* Communication with authorized services inside HeadPod.

Preserve the agent's ability to develop and execute application-specific backend software inside the container.

## Research resources

* Podman (https://docs.podman.io/): container isolation, persistent storage, networking, application hosting, controlled host–container communication.
* Browser isolation: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Element/iframe and https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP

An iframe alone must not be assumed to provide sufficient security. Consider separate origins, browser sandboxing, network restrictions and process isolation where required.

## Security requirements

Treat agent-generated HTML, JavaScript, filenames and filesystem content as untrusted.

Ensure that:

* File discovery respects the container boundary.
* Symbolic links and path traversal cannot expose host files.
* Agent-controlled content cannot access privileged host interfaces.
* Application rendering cannot access BackHead secrets.
* Agent-controlled applications cannot submit trusted user messages.
* Application discovery does not reintroduce vulnerabilities addressed by the PodHead security review.

Prefer serving application content from inside the container rather than performing unrestricted host-side file operations on agent-controlled paths.

## Acceptance criteria

* [ ] The persistent `carplayapps/` directory exists.
* [ ] Creating an HTML file creates an available application.
* [ ] Modifying an HTML file updates the application.
* [ ] Renaming an HTML file renames the application.
* [ ] Deleting an HTML file removes the application.
* [ ] Application discovery is deterministic.
* [ ] No additional agent registration tool is required.
* [ ] HTML, CSS and JavaScript are supported.
* [ ] Applications can be selected through the CarPlay interface.
* [ ] The trusted PodHead communication application remains available.
* [ ] Agent-developed applications cannot replace trusted applications.
* [ ] Agent-developed applications cannot access BackHead secrets or trusted user-input interfaces.
* [ ] Relevant automated tests pass.

## Completion gate

Using the trusted PodHead application, instruct the agent to create a new HTML application.

Verify that the application becomes available in CarPlay without modifying BackHead or manually registering the application.

Repeat the verification for modification, renaming and deletion.
