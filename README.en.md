# DSH task notifications

**Know when a task finishes or needs your input.** A local DeepSeek Harness plugin, in English and Russian.

`EN / RU` · `Local delivery` · [MIT](LICENSE) · [Русский README](README.md)

[Installation](#installation) · [What it does](#what-it-does) · [Verification](docs/verification.md)

![English notification settings in DSH, with system notification details switched off](docs/images/settings-en.png)

## Installation

1. In DeepSeek Harness, open **Plugins → Add plugin** and paste:

   ```text
   https://github.com/pavloniym/dsh-task-notifications
   ```

2. Enable the plugin and open **Settings → Task notifications**.
3. Choose **Test notification**, then switch to another application within five seconds. If no notification appears, check your browser or OS notification permissions.

If you still have the original plugin enabled, disable it to avoid duplicate notifications. The plugin follows the DSH language: English or Russian. Other languages fall back to English.

## What it does

| When                              | What happens                                                          |
| --------------------------------- | --------------------------------------------------------------------- |
| A task finishes or fails          | Shows the result. Background task reminders are optional.             |
| The agent needs approval or input | Shows a reminder, then dismisses it once the request is resolved.     |
| You're already viewing the chat   | Skips the duplicate reminder. Other DSH screens show an in-app card.  |
| DSH is in the background          | Uses a system notification. Clicking it opens the right conversation. |

### What appears on the lock screen

By default, system notifications show only the event type. Turn on **Details in system notifications** to include the conversation title and any error text. This setting does not change in-app cards.

Nothing is sent to external notification services. Short event metadata travels from the DSH host to its client.

## Compatibility and development

Installation and settings were checked in an isolated **DSH 0.3.0-rc.4** web profile on macOS. Native delivery from Electron was not tested. See [verification](docs/verification.md) for details.

```sh
npm ci
npm run check
```

Tests do not call a model. Based on [norths7ar/dsh-task-notifications](https://github.com/norths7ar/dsh-task-notifications/tree/211ba886b7f48ffa0621c7905ce0ca2ca5a3d8b9). [MIT license](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md).
