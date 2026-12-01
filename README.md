# Flutter BLoC Kit

A starting point for Flutter apps: **layered architecture inspired by Clean Architecture** (UI → BLoC → repository → data source, UI and BLoCs organised by feature) with **flutter_bloc + Freezed**, plus engineering standards, a working reference feature, tests and agent setup included.

**v2.1.1** · Flutter ≥ 3.44 · Dart ≥ 3.13 · Android, iOS, web

---

## What's inside

| Area | What you get |
|------|--------------|
| Architecture | UI → BLoC → Repository → API provider, one barrel import per app (`_standards/01`, `03`) |
| API layer | `ApiProvider` (Dio, base URL from `--dart-define`), interceptor (token, language, debug logs, 401 callback), typed exceptions, `AppApiResponse`, `PaginatedList<T>` |
| Reference feature | `items`: searchable infinite-scroll list with loading skeleton, empty and error states. Runs on demo data until you set `BASE_URL`. |
| Routing | GoRouter, named and nested routes, drawer, optional bottom-navigation shell |
| UI | `ResponsiveScaffoldWrapper` (mobile/tablet/desktop), form fields (incl. money and password), dropdowns, pickers, dialogs, filters and sorting, breadcrumb, app-bar menu, content layouts, skeletons, `app_theme_kit` theme |
| Localization | English + French (ARB), no hardcoded text |
| Utilities | Validators, money in minor units, secure storage, connectivity check, debounced BLoC events, date/number formatting, file download, clipboard |
| Errors | One `recordError` hook for all uncaught errors (plug in Crashlytics or Sentry) |
| Tests | `bloc_test` + `mocktail`, test helpers, 134 tests, screenshot harness (`tool/screenshots/`), Flutter driver entry point for agent checks |
| Standards | `_standards/`: binding rules for developers and AI agents |
| Agent setup | `CLAUDE.md` template, `.claude/settings.json`, skills setup guide |

---

## Start a new app

1. **Create the repo** from this template on GitHub (*Use this template*), then clone it.
2. **Rename** the package, app name and bundle ID:
   ```bash
   dart pub global activate rename
   rename setAppName --targets android,ios --value "My App"
   rename setBundleId --targets android,ios --value "com.example.myapp"
   ```
   Then rename the Dart package: `name:` in `pubspec.yaml`, `lib/flutter_bloc_kit.dart` → `lib/my_app.dart`, and every `package:flutter_bloc_kit/` import.
3. **Brand:** replace the colours in `lib/src/shared/utils/constant.dart` and the splash/icon assets.
4. **Generate code:** `flutter pub get`, `make codegen`, `make i18n`.
5. **Run:** `flutter run` (demo data) or `flutter run --dart-define=BASE_URL=https://api.example.com`.
6. **Make it yours:** write `CLAUDE.md`'s header and a `doc/` folder for your specs. Replace the `items` feature with your first real feature, copying its shape.
7. **Agent tooling (optional):** install the skills and register the MCP servers as described in `.claude/SKILLS.md`.

**Serverpod backend?** Follow `_standards/14_serverpod.md`: Serverpod's standard layout, with this kit as the `*_flutter` package.

**Desktop?** The kit ships `android/`, `ios/` and `web/`. Add desktop with `flutter create . --platforms windows` (or `macos`, `linux`). An app that won't run on web can delete `web/`.

---

## Commands

| Command | What it does |
|---------|--------------|
| `make codegen` | Freezed and asset code generation (`build_runner`) |
| `make i18n` | Localizations from `lib/src/core/l10n/*.arb` (`flutter gen-l10n`) |
| `make check` | Format, analyze, test: run before every commit |
| `make build-android` / `make build-ios` | Release builds |

Build-time configuration (`lib/src/core/environment.dart`):
```bash
flutter run --dart-define=env=prod --dart-define=BASE_URL=https://api.example.com
```

---

## Project layout

```
lib/
├── main.dart                 # runZonedGuarded → AppInitializer → Application
├── flutter_bloc_kit.dart     # root barrel: the only import app code uses
└── src/
    ├── core/                 # app, routing, layout, l10n, environment, colours
    ├── data/api/             # config/ (Dio, interceptor, errors) + one folder per API
    ├── domain/               # models/ (+ shared/) and repository/
    ├── features/             # home/, items/ (reference feature)
    └── shared/               # components/, extensions/, utils/
test/                         # mirrors lib/src/, helpers in test/helpers/
_standards/                   # engineering standards (start with README.md)
doc/                          # plans and specs
```

---

## Standards

The rules every change follows are in [`_standards/`](_standards/README.md): architecture, BLoC patterns, naming, API layer, models, UI, routing, i18n, pagination, Serverpod, testing, release, and the RULE-001 to RULE-051 checklist. When a project improves a generic rule, copy it back here.

The most important of these rules are also published as tested agent skills for any flutter_bloc app: [flutter-bloc-skills](https://github.com/afesohromeo/flutter-bloc-skills) (`npx skills add afesohromeo/flutter-bloc-skills`).

See [`CHANGELOG.md`](CHANGELOG.md) for what changed in v2.

---

## Credits

This kit started from [stevenosse/flutter_boilerplate](https://github.com/stevenosse/flutter_boilerplate) by [@stevenosse](https://github.com/stevenosse).

## Licence

[MIT](LICENSE). The kit started from flutter_boilerplate, also MIT; its copyright notice is kept in [LICENSE](LICENSE).
