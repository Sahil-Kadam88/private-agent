# Contributing to PrivateAgent

A good first contribution is a reproducible bug report, a clearer setup step or a small test. Read the [code of conduct](CODE_OF_CONDUCT.md) and search [existing issues](https://github.com/Sahil-Kadam88/private-agent/issues) first. For security concerns, use [private reporting](SECURITY.md).

## Set up a development copy

1. [Fork PrivateAgent](https://github.com/Sahil-Kadam88/private-agent/fork) and clone your fork. Replace `YOUR-USERNAME` below with your GitHub handle.
2. Install Flutter 3.47.5 and JDK 17. For device testing, set up the Android SDK and an Android 8.0 or newer emulator or test device.
3. Create a branch for one change.

```bash
git clone https://github.com/YOUR-USERNAME/private-agent.git
cd private-agent
git remote add upstream https://github.com/Sahil-Kadam88/private-agent.git
git switch -c fix/replay-cancellation
flutter doctor -v
flutter pub get --enforce-lockfile
```

The branch name is an example. If you intentionally change a dependency, run `flutter pub get` and review the changes to `pubspec.lock`.

## Choose the right check

| Change | How to check it |
| --- | --- |
| Documentation | Preview the Markdown and open the links you changed. |
| Dart logic or widgets | Format the edited files with `dart format`. Add a focused test under `test/`. |
| Accessibility, gestures or overlay | Exercise the change on a device you control. Check service-off, pause, cancel and retry behavior. |
| Model, voice or Telegram integration | Use synthetic input. Describe which data leaves the device, who can trigger an action and how a user can disable it. |

For application changes, run the same analysis and tests as CI.

```bash
flutter analyze --no-pub --no-fatal-warnings --no-fatal-infos
flutter test --no-pub
```

CI reports warnings and informational messages. Analyzer errors and failed tests block a successful run. The [README](README.md) explains how to use a local mock provider for the scripted YouTube search.

## Open a pull request

- Target `main` and link the issue if there is one. Explain what changed and how to reproduce the old and new behavior.
- List the commands you ran and any checks you skipped. Include the Android version for device tests.
- Remove API keys, bot tokens, account identifiers, chat history, screen dumps and signing material from the diff and attachments.
- Update the [changelog](CHANGELOG.md) for user-visible changes. Preserve third-party notices and identify the source and license of new dependencies or assets.

Submit only work you have the right to contribute. Contributions are governed by the [Apache License 2.0](LICENSE), including section 5. See [governance](GOVERNANCE.md) for review and release decisions.
