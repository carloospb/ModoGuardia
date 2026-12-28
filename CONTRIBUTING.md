# Contributing to ModoGuardia

Thanks for helping improve local, privacy-conscious on-call alerting.

1. Search existing issues or open an issue describing the problem, Android version, device manufacturer, expected behaviour and reproducible steps. Use fictional names and numbers, never real messages or contacts.
2. Fork or create a branch from `main`. Keep changes scoped to one real problem.
3. Keep rule logic in `domain/` and platform interactions in the relevant Android package. Use public Android APIs; avoid reading chat databases or bypassing permission prompts.
4. Add or update tests, including a regression test for bug fixes. Run `bash gradlew testDebugUnitTest assembleDebug`. For alarm behaviour, also follow [the manual device checklist](docs/PRUEBA-MANUAL.md).
5. Open a PR with a clear summary, motivation, test results, and remaining limitations. Do not claim tests were run if they were not.

### Good first improvements

- Reproduce device-specific notification behaviour using synthetic test fixtures.
- Translate documentation and interface copy without changing behaviour.
- Improve accessibility labels, keyboard navigation or small-screen layouts.
- Add regression cases for ambiguous notifications and duplicate alerts.

**Privacy:** Never submit real notification content, contact lists, private logs, credentials or signing material. Do not include production screenshots without redacting personal information.
