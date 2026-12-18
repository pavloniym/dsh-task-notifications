# DSH task notifications

[Русский](README.md)

A local DeepSeek Harness plugin for completed or failed tasks, approval requests, and questions from the agent. Background task reminders are optional.

## Installation

1. Open **Plugins → Add plugin** in DSH and enter `https://github.com/pavloniym/dsh-task-notifications`.
2. Enable the plugin and open **Settings → Task notifications**.
3. Choose **Test notification**, then switch to another application within five seconds. If system notifications are blocked, check your browser and OS permissions.

Disable the original plugin if it is still enabled to avoid duplicate notifications. The plugin follows the DSH language: Russian or English, with English as the fallback.

## What appears

- The open conversation does not get duplicate reminders. Elsewhere in DSH, a card appears in the app; in the background, the plugin uses a system notification.
- Clicking a notification opens the conversation. Resolving a question or approval request dismisses the corresponding reminder.
- **Details in system notifications** is off by default. Enable it to show the conversation title and any error text. Those details may appear on the lock screen. This setting does not change in-app cards.
- The plugin does not send notifications to external services. Short event metadata between the DSH host and its client is not a separate copy of the chat history.

## Development

`npm ci` · `npm run check` · `npm pack --dry-run`

Tests do not call a model. See [compatibility checks](docs/verification.md), the [MIT license](LICENSE), and [third-party notices](THIRD_PARTY_NOTICES.md).

Based on [norths7ar/dsh-task-notifications](https://github.com/norths7ar/dsh-task-notifications/tree/211ba886b7f48ffa0621c7905ce0ca2ca5a3d8b9).
