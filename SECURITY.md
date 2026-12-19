# Security policy

## Report a vulnerability privately

On the [Security tab](https://github.com/Sahil-Kadam88/private-agent/security), choose **Report a vulnerability** if GitHub offers it. You can also try the [private report form](https://github.com/Sahil-Kadam88/private-agent/security/advisories/new).

If the form is unavailable, [open a minimal issue](https://github.com/Sahil-Kadam88/private-agent/issues/new) titled **Private security contact requested** and ask @Sahil-Kadam88 for a confidential channel. Share no technical details, attachments or affected account information in that issue.

In the private report, include the app version or commit, Android version, required permissions, impact, minimal reproduction steps and a redacted example using test data. Mention any known workaround. Test only on devices and accounts you control or have permission to use.

The [core maintainer](MAINTAINERS.md) prioritizes fixes on `main` and the most recent affected PrivateAgent release. Older builds may require an upgrade. Please coordinate publication of reproduction details with the maintainer.

## What to protect

| Feature | Exposure | Precaution |
| --- | --- | --- |
| Android Accessibility | The service can read visible UI labels, type text and perform gestures. | Start with a test device and a harmless goal. Disable the service in Android Settings when you finish. |
| Model requests | Goals, recent steps and screen text can reach the selected provider. Text on screen may mislead the model. | Check the endpoint before use. Close sensitive apps and supervise each run. |
| Skill replay and history | Saved actions and logs may contain entered text. Similar goals can trigger a stored sequence. | Disable replay for sensitive tasks. Inspect logs before sharing and clear history after testing. |
| Telegram | A permitted chat can request actions and screenshots. Without an allowlist or a saved owner, the first chat becomes the owner. | Keep control disabled unless needed. Set **Allowed chat IDs** before enabling it and verify the owner. |
| Local storage | Provider keys and bot tokens are saved in `SharedPreferences` without app-level encryption. | Use limited test credentials. Revoke or rotate exposed keys and stop Telegram control immediately if its token leaks. |
| APK signing | The current release build configuration uses a debug key. | Use a dedicated protected signing key for distribution. Keep keystores and signing properties out of Git. |

For unexpected actions, cancel the task, turn off the accessibility service and disconnect remote control. Review any actions already completed in the affected apps.
