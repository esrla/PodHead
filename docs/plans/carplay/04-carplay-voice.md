# 04 – CarPlay voice interaction

Common rules: [common.md](common.md). Prerequisite: plan 03 verified.

## Objective

Enable natural spoken interaction with PodHead through the vehicle's microphone and speakers.

## Scope

Implement:

* Microphone audio capture.
* Speech-to-text.
* Submission of transcribed user instructions to the existing agent loop.
* Text-to-speech.
* Audio playback through the vehicle.

Investigate whether the vehicle's physical voice activation button can be used.

Keep the trusted voice channel outside HeadPod.

Reuse the existing text-based interaction from plan 03.

## Research resources

* OrangeCar (https://github.com/sbuysse/orangecar): CarPlay microphone access, audio transport and playback, vehicle input events, voice activation events.
* whisper.cpp (https://github.com/ggml-org/whisper.cpp): potential local speech-to-text.
* Piper (https://github.com/OHF-Voice/piper1-gpl): potential local text-to-speech.
* Azure Speech (https://learn.microsoft.com/en-us/azure/ai-services/speech-service/): potential cloud speech recognition and synthesis.
* Azure AI Foundry (https://learn.microsoft.com/en-us/azure/ai-foundry/): relevant speech and conversational model capabilities.

Evaluate local and remote alternatives based on:

* Raspberry Pi 4 compatibility.
* Latency.
* CPU and memory consumption.
* Norwegian language support.
* Conversational quality.
* Authentication requirements.
* Offline functionality.

Do not assume that a particular speech provider is required.

## Acceptance criteria

* [ ] Audio can be captured from the vehicle's microphone.
* [ ] Speech is converted into text.
* [ ] Transcribed instructions reach the existing agent loop.
* [ ] Agent responses can be played through the vehicle's speakers.
* [ ] Voice and text interaction reuse the same agent functionality.
* [ ] Secrets remain outside HeadPod.
* [ ] Agent-controlled applications cannot directly submit synthetic user instructions through the trusted voice interface.
* [ ] Agent-generated audio cannot automatically authorize privileged actions.
* [ ] Existing text interaction remains operational.
* [ ] Relevant automated tests pass.

## Security considerations

Audio is not inherently proof of user identity.

Investigate and mitigate:

* Agent-generated speech captured by the microphone.
* Replay attacks.
* Synthetic input events.
* Unintended microphone activation.
* Instructions originating from passengers or external audio.

Document remaining limitations rather than claiming that microphone access alone authenticates the user.

## Completion gate

Verify spoken interaction using the actual vehicle microphone and speakers.
