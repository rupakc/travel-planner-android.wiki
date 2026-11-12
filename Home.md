# Travel Planner for Android

Wiki index for the native Android app (Kotlin, Compose, Material 3). The app is a companion to the
[travel-planner web app](https://github.com/rupakc/travel-planner): same backend, account and plans.
Source of truth for scope: the [design spec](https://github.com/rupakc/travel-planner-android/blob/main/docs/superpowers/specs/2026-11-05-android-app-design.md).

## Start here

- [README](https://github.com/rupakc/travel-planner-android/blob/main/README.md) - what it is and quick start
- [Architecture](Architecture), [Modules](Modules)
- [Play (game)](Play)
- [Adding-a-Feature](Adding-a-Feature), [Foundation-Interfaces](Foundation-Interfaces)

## Building blocks

- [Networking-and-SSE](Networking-and-SSE), [Backend-Integration](Backend-Integration)
- [Data-and-Offline](Data-and-Offline)
- [Design-System-and-Theming](Design-System-and-Theming), [Localization](Localization), [Accessibility](Accessibility)
- [Search-and-Filter](Search-and-Filter)
- [Telemetry-and-Privacy](Telemetry-and-Privacy)
- [Onboarding-and-Traveller-Types](Onboarding-and-Traveller-Types) (written by the onboarding team)
- [Notifications-and-Push](Notifications-and-Push), [Firebase-Setup](Firebase-Setup) (written by the push team)

## Quality and operations

- [Testing](Testing), [Performance](Performance), [Security](Security)
- [Scaling](Scaling), [Release](Release), [Troubleshooting](Troubleshooting)

## Reference

- `reference/api-contract.md` - backend contract read from code: [api-contract](https://github.com/rupakc/travel-planner-android/blob/main/docs/reference/api-contract.md)
- Web UI inventory (copy, tokens): [web-ui-inventory](https://github.com/rupakc/travel-planner-android/blob/main/docs/reference/web-ui-inventory.md)
- Decision log: [MEMORY](https://github.com/rupakc/travel-planner-android/blob/main/MEMORY.md)

Pages marked "Planned" describe work that is specified but not yet merged. The pages describe `main` after the review-round-4 fix pass FP3;
the notifications/push performance fix pass (FP1) has landed; the UI/accessibility/i18n fix pass (FP2) may land separately and update its pages then.
