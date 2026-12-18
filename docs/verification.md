# Verification / Проверка

| Check                                            | Result                                                                                                                |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| Lint, formatting and offline suite               | 31 tests passed, including completion, errors, requests, navigation, localization, and OS notification privacy opt-in |
| macOS, DSH 0.3.0-rc.4 web host, isolated profile | Installed the tarball and booted a loopback host; Chromium loaded the English and Russian settings                    |
| Details switch in Russian UI                     | Default off → on → reopen settings and still on → off                                                                 |
| Events route on the same host                    | HTTP 401 without a DSH session; HTTP 200 in the authorized browser                                                    |
| `npm audit --omit=dev`                           | No known runtime advisories returned at the time of verification                                                      |
| Native OS notification delivery                  | Simulated by the offline suite; not tested with the Electron UI or on a physical lock screen                          |

The plugin uses the host's authenticated local HTTP routes and Chromium's Notification API. The Windows-only activation code launches the known DSH executable with a fixed URI; caller-provided command lines are not accepted. The switch controls only the OS preview, not what the authorized DSH client receives. This is a scoped code review, not a guarantee of security or future DSH compatibility.

Проверено в отдельном веб-профиле DSH 0.3.0-rc.4 на macOS. Настройки открылись на русском и английском. Переключатель выключен по умолчанию, и его значение сохраняется при повторном открытии настроек. Системные уведомления проверены в тестах с подставным API, а не в Electron или на реальном экране блокировки.
