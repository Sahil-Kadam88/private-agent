# PrivateAgent

Automate Android tasks with a model you choose. In **Genie** mode, PrivateAgent reads the visible interface through Android Accessibility and can tap, type, scroll or open an app. In **Chat** mode, you can talk to the model without running a task.

**Core Maintainer** · [Sahil Dashrath Kadam](https://github.com/Sahil-Kadam88) · [Apache 2.0](LICENSE) · [Contribute](CONTRIBUTING.md) · [Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md)

> [!IMPORTANT]
> Use a test device or emulator for your first run. A remote model can receive visible screen text and your goal. Keys and bot tokens are stored without app-level encryption. Leave Telegram disabled until you configure trusted chat IDs. Review the [security guide](SECURITY.md) before granting access.

## Getting started

### Run from source

The [v1.1.0 release](https://github.com/Sahil-Kadam88/private-agent/releases/tag/v1.1.0) used Flutter 3.47.5, JDK 17, Android SDK 36 and NDK 28.2.13676358. The app requires Android 8.0 (API 26) or newer. Screenshots require API 30 or newer.

```bash
git clone https://github.com/Sahil-Kadam88/private-agent.git
cd private-agent
flutter doctor -v
flutter pub get --enforce-lockfile
flutter devices
flutter run
```

Connect one Android device or start an emulator before running the app. If multiple devices appear, use `flutter run -d DEVICE_ID` with the ID from `flutter devices`.

### Try a first task

1. In onboarding or **Settings → AI Provider**, choose a provider and model. Check the base URL, enter a key if required and tap **Save changes**.
2. Try **Chat** with a short question to check the model connection.
3. For automation, enable **PrivateAgent Screen Control** in Android Accessibility settings. Close apps that display personal data.
4. Select **Genie** and enter *Open Calculator*. Watch the run and check that Calculator opens. Cancel if the agent takes an unexpected action.
5. Turn off the accessibility service when you finish testing.

### Connect a local model over USB

If Ollama runs on your development computer, start the server with a model you have installed. With a USB debugging connection to your own test device, run `adb reverse tcp:11434 tcp:11434`. Select **Ollama**, set the base URL to `http://127.0.0.1:11434/v1` and enter the installed model name. Remove the mapping after use with `adb reverse --remove tcp:11434`.

Without port forwarding, the phone's loopback address points to the phone itself. A local model keeps model requests on your own hardware. Telegram, speech services and apps you open may still use the network.

## Features

| Capability | Description |
|---|---|
| **Genie and Chat** | Choose Genie for supervised device actions or Chat for a conversation with the model. |
| **Skill memory** | Replay a saved task locally when its goal matches. If a replay fails, the app removes the stale skill and can ask the model to plan again. |
| **Model selection** | Use a provider preset or configure an OpenAI-compatible chat completions endpoint, including a local Ollama server. |
| **Screen automation** | Native Android accessibility service for screen dumps, taps, text input, swipes, scroll, back/home/recents and API 30+ screenshots. |
| **Optional Telegram control** | Receive tasks and send results or screenshots to permitted chats. Configure an allowlist before enabling the bot. |
| **Voice interface** | Speech-to-text input on the home bar and overlay, text-to-speech replies on task completion. |
| **Overlay assistant** | Launch, pause or cancel tasks from a floating panel over another app. |
| **Recovery** | Detect repeated actions or unchanged screens and try scrolling, waiting or going back. |
| **System integration** | App launching (fuzzy package/name matching), local notifications on completion, sharing task logs, contacts/microphone/notification permissions during onboarding. |
| **Local storage** | Settings, task history and replayable skills use Android preferences. See [Security](SECURITY.md) for storage and sharing risks. |
| **Light and dark themes** | The app uses a white, black and red palette with shared color and spacing tokens. |

## How a task runs

```mermaid
flowchart TD
    A["Check accessibility access"] --> B{"Matching skill?"}
    B -->|Yes| C["Replay saved steps"]
    C -->|Success| H["Record task result"]
    C -->|Failed| D["Read visible UI"]
    B -->|No| D
    D --> E["Request one model action"]
    E -->|Done| H
    E -->|Action| F["Act and check repetition"]
    F -->|Continue| D
    F -->|Step limit| H
```

- **Observe.** The Android service skips PrivateAgent's own window and returns labelled or interactive nodes. A node includes its label, class, coordinates and interaction flags.
- **Plan.** `AiService` sends the goal, UI description and recent steps to `/chat/completions` with a 60-second timeout. Three consecutive parsing failures stop the task.
- **Act.** `TaskExecutor` uses the Android method channel to execute the selected action. The default step limit is 15. If the same action repeats three times or the screen stays unchanged, recovery cycles through scrolling, waiting and going back.
- **Remember.** With skills enabled, successful sequences can be stored for reuse. The matcher checks the normalized goal first, then looks for a token Jaccard similarity of at least 0.75. A successful replay skips the model call.

A model reply can select a labelled control like this.

```json
{"action":"click_text","params":{"text":"Search"},"reasoning":"Open the search field","is_complete":false}
```

See [TaskStep](lib/models/task_step.dart) for the action names and [TaskExecutor](lib/services/task_executor.dart) for execution and cancellation.

### Optional Telegram control

Set **Allowed chat IDs** before turning on **Enable Telegram control**. If the list and saved owner are both empty, the first chat to contact the bot becomes the owner. When a Telegram task finishes, the app sends the result and attempts to send a screenshot to the originating chat. Keep this integration off if you do not need remote access.

| Command | Result |
| --- | --- |
| `/status` | Show task and accessibility state |
| `/screenshot` | Send a screenshot on supported devices |
| `/cancel` or `/stop` | Request cancellation of the current task |
| A text goal | Start a task if the executor is free |

### Overlay

A separate Flutter entry point, `overlayMain()`, displays the floating controls. It receives task state and recent messages over `shareData` and sends start, pause, resume and cancel commands back to the main app.

## Tech stack

### Application layer

| Technology | Version / choice | Used for |
|---|---|---|
| **Flutter** | 3.47.5 (stable) | UI framework, Material 3 widgets |
| **Dart** | 3.13.4 (`sdk ^3.12.2`) | App logic, agent loop, services |
| **State management** | `ChangeNotifier` + listeners | Singletons (`TaskExecutor`, `SettingsService`, `TelegramService`) observed by screens — no external state package |
| `http` | ^1.4.0 | OpenAI-compatible chat completions + Telegram Bot API |
| `flutter_markdown_plus` | ^1.0.12 | Selectable markdown agent messages |
| `shared_preferences` | ^2.5.5 | Settings, task history, skill memory (JSON blobs) |
| `speech_to_text` / `flutter_tts` | ^7.4 / ^4.2 | Voice input and spoken results |
| `flutter_overlay_window` | ^0.5.0 | Floating bubble + panel (separate engine) |
| `flutter_local_notifications` | ^22.3 | Task-completion notifications |
| `permission_handler` | ^12.0.1 | Mic / notifications / contacts permission flow |
| `installed_apps` | ^2.1.1 | Installed-app index for `open_app` |
| `android_intent_plus` / `url_launcher` | ^6.1 / ^6.3 | Dialer, settings, app-info intents |
| `share_plus` | ^13.3 | Sharing task logs |
| `volume_controller` / `screen_brightness` / `shizuku_api` | — | System-control surface (present, partially unwired) |
| `flutter_contacts` / `intl` / `uuid` | — | Contacts permission, date formats, entity IDs |

### Native Android layer

| Technology | Version | Used for |
|---|---|---|
| **Kotlin** | 2.3.20 | `MainActivity` (channel handler), `AgentAccessibilityService` |
| **Android Gradle Plugin** | 9.0.1 (Gradle 9.1.0, Kotlin DSL) | Build |
| **Java / JVM target** | 17 | Source/target for app and plugins (aligned repo-wide) |
| **compileSdk / targetSdk** | 36 | Android 16 |
| **minSdk** | 26 | Android 8.0+ (foreground-service types, gesture APIs) |
| **AccessibilityService** | `typeAllMask`, interactive-window flags | Screen hierarchy dumps, `GestureDescription` taps/swipes, `ACTION_SET_TEXT`, global actions, `takeScreenshot` (API 30+) |
| **R8** | `minifyEnabled` + `shrinkResources` | Release code/resource shrinking |
| **Adaptive icons** | Vector drawable + color background | Black-circle launcher icon |

### MethodChannel bridge

`com.privateagent/accessibility` — Dart (`screen_automation_service.dart`) ⇄
Kotlin (`MainActivity.kt` → `AgentAccessibilityService.instance`):

| Method | Purpose |
|---|---|
| `isServiceEnabled` | Is the accessibility service connected |
| `dumpScreen` | Serialized visible UI tree (throws `SERVICE_OFF` when unbound) |
| `clickAt` / `swipe` / `scroll` | Gesture dispatch (native scroll action first, gesture fallback) |
| `typeText` / `pressKey` | `ACTION_SET_TEXT`, global actions (back/home/recents/lock/…) |
| `takeScreenshot` | PNG → base64 (API 30+) |
| `openAccessibilitySettings` / `openAppInfoSettings` | Open the Android settings or app information screen |

### AI providers

| Provider | Preset base URL |
|---|---|
| DeepSeek (default) | `https://api.deepseek.com/v1` |
| OpenAI | `https://api.openai.com/v1` |
| OpenRouter | `https://openrouter.ai/api/v1` |
| NVIDIA NIM | `https://integrate.api.nvidia.com/v1` |
| Gemini (OpenAI-compat) | `https://generativelanguage.googleapis.com/v1beta/openai` |
| **Ollama (local)** | `http://127.0.0.1:11434/v1` (cleartext allowed) |
| Custom | any OpenAI-compatible `/chat/completions` endpoint |

Use **Save changes** after editing the base URL, API key or model. The settings tests cover preservation of a custom Ollama model.

## Architecture

```
lib/
├── main.dart                    # Entry point, Telegram & overlay wiring, overlayMain()
├── app.dart                     # MaterialApp, theme mode, onboarding gate
├── models/                      # ChatMessage, Skill, ScreenNode, TaskStep, TaskHistoryEntry
├── screens/
│   ├── home/                    # Live transcript, input + voice, mode switcher, sessions drawer
│   ├── onboarding/              # 4-page first-run setup (welcome, a11y, AI key, permissions)
│   ├── sessions/                # Session detail (log → chat bubble replay)
│   ├── history/                 # Task history (expand, share, swipe-delete, clear)
│   └── settings/                # AI provider, agent loop, Telegram, appearance
├── services/
│   ├── task_executor.dart       # The observe → think → act loop (+ chat mode)
│   ├── ai_service.dart          # OpenAI-compatible client + system prompt
│   ├── screen_automation_service.dart  # Accessibility MethodChannel bridge
│   ├── skill_memory_service.dart      # Macro replay memory
│   ├── recovery_engine.dart     # Stuck-state recovery
│   ├── telegram_service.dart    # Bot long-poll remote control
│   ├── voice_service.dart       # STT / TTS
│   ├── system_control_service.dart    # Volume, brightness, intents, notifications
│   ├── app_launcher_service.dart      # Installed apps & launching
│   └── settings_service.dart    # Persisted settings (single source)
├── overlay/overlay_app.dart     # Floating bubble + panel (own engine/isolate)
├── theme/                       # app_colors, app_theme, app_spacing (60-30-10)
└── widgets/                     # ChatBubble, StatusChip, AppLogo

android/app/src/main/kotlin/com/privateagent/private_agent/
├── MainActivity.kt              # MethodChannel handler
└── AgentAccessibilityService.kt # Dump, gestures, screenshots
```

**Persistence keys** stored in `SharedPreferences` include `ai_*` (provider, base URL,
key, model, sampling), `agent_*` (max steps, delay, skills on/off),
`telegram_*` (enable, token, chats, owner, offset), `ui_app_mode`,
`ui_theme_mode`, `onboarding_complete`, `voice_feedback`,
`task_history_v1` (≤ 50 JSON entries), `skill_memory_v1` (≤ 100 skills).

## Design system (60-30-10)

The shared palette lives in `lib/theme/app_colors.dart` and the theme in `lib/theme/app_theme.dart`.

| Share | Role | Values | Where |
|---|---|---|---|
| **60%** | Primary backgrounds | `#FFFFFF`, `#F4F4F4`, `#EDEDED` | Scaffold, cards, inputs, dialogs, drawer |
| **30%** | Secondary surfaces & type | `#000000`, `#111111`, `#1A1A1A` | App bar, typography, user chat bubbles, active-task bar, overlay bubble/panel |
| **10%** | Accent | `#E21B23` (pressed `#B51218`, tint `#FDE7E8`) | CTAs, send button, selected chips/segments, switches, sliders, progress, step chips, active mic |

Status colors include success `#1B8A3A` · warning `#D98C00` · error `#D71920`.
Borders use `#D9D9D9` and muted text uses `#6B6B6B`. Dark theme maps the primary
background to `#111111` and keeps the same red accent.

The launcher icon is a **simple solid black circle** (adaptive vector icon on
white, plus density fallbacks) — regenerate everything with
`tool/generate_black_circle_icons.ps1`.

## Building the APK

```bash
# Universal release APK (all ABIs) — R8 minified + resource-shrunk
flutter build apk --release
# → build/app/outputs/flutter-apk/app-release.apk

# Separate APKs for each architecture
flutter build apk --release --split-per-abi
# → app-arm64-v8a-release.apk     (64-bit ARM)
# → app-armeabi-v7a-release.apk   (older 32-bit devices)
# → app-x86_64-release.apk        (emulators)
```

The [v1.1.0 build report](FINAL_REPORT.md) recorded these sizes.

| APK | Size | vs universal |
|---|---|---|
| `app-release.apk` (universal) | **55,231,153 B (52.7 MB)** | — |
| `app-arm64-v8a-release.apk` | **19,405,903 B (18.5 MB)** | **−65.0 %** |
| `app-armeabi-v7a-release.apk` | **16,962,075 B (16.2 MB)** | −69.4 % |
| `app-x86_64-release.apk` | **20,955,211 B (20.0 MB)** | −62.2 % |

> ⚠️ Release builds are currently **signed with the debug keystore** (project
> default). Add your own signing config in `android/app/build.gradle.kts`
> before store distribution.

## Development

[PrivateAgent CI](.github/workflows/ci.yml) checks tracked files for common credentials, analyzes the Dart code and runs the Flutter tests. To verify a release build without publishing it, select **Actions → PrivateAgent CI → Run workflow** on GitHub.

```bash
flutter analyze --no-pub --no-fatal-warnings --no-fatal-infos
flutter test --no-pub
```

### Try the scripted provider

The [mock server](tool/mock_llm.py) simulates a YouTube search for lofi music. It follows that script regardless of the goal. Use a disposable test account and synthetic data. It writes request content to `/tmp/mock_llm_requests.log` on the development computer.

```bash
# In one terminal on the development computer
python3 tool/mock_llm.py

# In a second terminal, with the Android test device connected
adb reverse tcp:8787 tcp:8787
```

Choose **Custom**, set the base URL to `http://127.0.0.1:8787/v1` and enter `mock` as the model. Save the changes. After testing, stop the server, remove the port mapping with `adb reverse --remove tcp:8787` and clear the test log.

## Privacy and control

- A hosted model can receive goals, screen text, recent actions and chat content. Choose an endpoint you trust.
- Android preferences retain settings, up to 50 history entries and up to 100 skills. A saved task can include text you typed.
- Speech processing depends on your Android speech service. Optional Telegram control can send screenshots and status messages.
- Review shared logs for personal data. Cancel a task and disable the accessibility service if the app behaves unexpectedly.

## Community

[Report a bug or suggest a feature](https://github.com/Sahil-Kadam88/private-agent/issues/new/choose) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Security reports](SECURITY.md)

[Sahil Dashrath Kadam](https://github.com/Sahil-Kadam88) is the **Core Maintainer** of this repository. See [Maintainers](MAINTAINERS.md) for contact information and [Governance](GOVERNANCE.md) for project decisions. The [commit history](https://github.com/Sahil-Kadam88/private-agent/commits/main/) credits contributors, including the earlier work in [AbuZar-Ansarii/PrivateAgent](https://github.com/AbuZar-Ansarii/PrivateAgent).

## License

PrivateAgent in this repository is licensed under the [Apache License, Version 2.0](LICENSE). Third-party components retain their respective licenses and notices.
