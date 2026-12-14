# BrightCalls

A small desktop window that helps you find your next question during a sales call.

**Design stage.** There is no installable app yet. This repository is the home of the open-source desktop project. The examples below describe the intended experience.

## A moment on a call

Your prospect says, “We tried an agency last year. It didn't work out.”

BrightCalls brings up one question.

> What happened last time that you'd want to avoid this time?

Expand the window to see which parts of your playbook you've covered. Collapse it to a listening indicator when the conversation is flowing.

## The first version

- Paste a sales script or start with a simple discovery playbook.
- Choose how to transcribe and process the conversation.
- Start listening when everyone has agreed. Pause or stop at any time.
- Follow one suggestion at a time, or ask for help when you lose your place.

## Where would my call go?

The design goal is to keep BrightDesk servers out of the call. No BrightCalls account should be required.

| Planned configuration | Processing |
| --- | --- |
| On device | Local models process audio and text on your computer. |
| Your providers | Audio goes directly to your chosen transcription service. Your chosen AI service receives relevant text and playbook context. Each provider's data policies apply. |

We plan to keep call history off by default, store provider keys in the operating system's credential store and require an explicit choice before sending data to a cloud service. These are design goals pending implementation and testing.

## Contributing

Have an example of a moment when you lost your place on a call? [Open an issue](https://github.com/brightdesk-ai/brightcalls-desktop/issues/new) with a fictional conversation and the one cue you would have wanted. Please leave out real transcripts, customer details, API keys and proprietary playbooks.

See [Contributing](CONTRIBUTING.md) for scope and [Security](SECURITY.md) for private reporting.

## License

[MIT](LICENSE). You can fork BrightCalls, adapt it to your workflow and distribute your own version under the terms of the license.
