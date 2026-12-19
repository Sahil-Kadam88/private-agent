# PrivateAgent roadmap

These are proposed priorities. The [changelog](CHANGELOG.md) records what has shipped. To help, search [open issues](https://github.com/Sahil-Kadam88/private-agent/issues) or propose a small change with a test case.

## Protect user control

- [ ] Move provider keys and Telegram tokens into platform-backed secure storage. Test upgrades from existing preferences and removal on sign-out or reset.
- [ ] Require explicit local confirmation before pairing a Telegram chat. Verify an unapproved chat cannot request a screenshot or start a task.
- [ ] Ask for confirmation before sending a message, deleting data or making a purchase, including during saved skill replay. Test that cancelling leaves the action undone.

## Improve reliability

- [ ] Add tests for repeated screens, malformed model responses and cancellation during replay. Use synthetic screen data so tests run without credentials.
- [ ] Make the active endpoint and data sent to it visible during setup. Verify the local development path on both an emulator and a USB-connected device.
- [ ] Test the accessibility service on Android API 26 and on an API 30+ device with screenshot support.

## Prepare distribution

- [ ] Separate development signing from production signing. Verify the certificate on a release candidate and test upgrades before publishing.
- [ ] Inventory dependency and asset licenses, preserve required notices and publish checksums alongside reviewed APKs.
