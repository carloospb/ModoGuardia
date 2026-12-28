# ModoGuardia

**An Android on-call alerting companion** · authored by CarlosPB.

ModoGuardia helps people who are on call notice notifications and incoming calls that meet configurable rules. It processes matching locally and raises a persistent alarm when a qualifying event arrives. It does not replace a certified emergency alerting system.

- Monitor notifications by application, conversation or keywords.
- Select incoming calls by contact or number using Android's supported APIs.
- Test the alarm, inspect system readiness and review a local event history.
- Keep notification matching offline; network access is used for the optional update mechanism.

## Build and test

Android 10+ (API 29), JDK 17, Android SDK 35. Open the project in Android Studio or run:

```bash
bash gradlew testDebugUnitTest assembleDebug
```

Debug APK: `app/build/outputs/apk/debug/`. Production signing credentials are intentionally not included. Do not use the debug signature for an official release.

## Architecture

- `domain/`: notification/call matching and deduplication (pure Kotlin).
- `data/`: local settings, rules and history.
- `service/`, `alarm/`: Android notification listener and alarm lifecycle.
- `ui/`: Jetpack Compose interface.
- `update/`: optional update mechanism.

See the [Spanish README](README.md), [architecture](docs/ARQUITECTURA.md), [permissions](docs/PERMISOS.md), and [limitations](docs/LIMITACIONES.md).

**Reliability limits:** Android permissions, manufacturer background restrictions, Do Not Disturb, and apps that suppress their notifications may prevent alerts. Test on a real device with your intended configuration before relying on it; keep an independent backup alerting channel.

## Contributing

Start with [CONTRIBUTING.md](CONTRIBUTING.md). Please use synthetic notification and call data when reporting problems. For security or privacy issues, see [SECURITY.md](SECURITY.md).

The repository is publicly readable. Redistribution rights are subject to the applicable licenses; a project-wide open-source license must be confirmed by the maintainer.
