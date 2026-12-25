# Waypost Bookshelf Live

A clean, Apache-2.0, 100% pure Heyon cross-platform native app compiled from one shared `.heyx` codebase ([`app/BookshelfApp.heyx`](app/BookshelfApp.heyx)) for **iOS**, **Apple TV (tvOS)**, **Android**, **Google TV (Android TV)**, and **macOS**, backed by the 5-route **Waypost Bookstore API** ([`server/bookstore_api.hey`](server/bookstore_api.hey)).

Zero JavaScript engine. Zero HTML WebView. Zero server database drivers in native client binaries.

## Official Packages (from `heyon.dev` Registry)

Declared in [`hey-package.json`](hey-package.json) and pinned in [`hey.lock.json`](hey.lock.json):

- `hey_native` (`0.2.0`) — `.heyx` compiler, keyed reconciler, Yoga Flexbox layout, typed effects, headless test harness
- `hey_waypost_native` (`0.1.0`) — fail-closed `WaypostOrigin`, `WaypostNativeClient`, live polling & JSON decoding
- `hey_ios` (`0.1.3`) — iOS / iPadOS UIKit native host & simulator/device adapter
- `hey_ios_tv` (`0.1.3`) — Apple TV (tvOS) focus engine, `<Shelf>`, CoreImage `<QRCode>`
- `hey_android` (`0.1.3`) — Gradle-free Android 16 (16 KB aligned ARM64 JNI) APK builder
- `hey_android_tv` (`0.1.2`) — Google TV / Android TV Leanback APK builder
- `hey_tv` (`0.1.2`) — Living-room TV scene contract (`Television`)
- `hey_mac` (`0.1.2`) — macOS AppKit desktop preview `.app` builder

## Project Layout

```text
bookshelf_live/
├── hey-package.json            # Official registry manifest (heyon.dev)
├── hey.lock.json               # SHA-256 verified lockfile
├── config/build_info.hey       # Build metadata (updated by platform adapters)
├── app/
│   ├── BookshelfApp.heyx       # Shared cross-platform Phone + 10-foot TV UI
│   ├── book_contract.hey       # Pure shared Book DTO & validation (zero pkg:* deps)
│   └── platform_shell.hey      # Platform/TV detection & WaypostOrigin client setup
├── server/
│   └── bookstore_api.hey       # 5-route Waypost Bookstore API server
├── specs/
│   ├── bookshelf_ui_spec.hey   # Phone + TV UI, filters, focus & QRCode spec
│   └── bookstore_live_sync_spec.hey # Live 5-route TCP server + POST /items sync spec
└── bin/
    ├── transpile               # Transpiles app/*.heyx -> build/app/*.hey
    ├── build-target            # Official adapter runner for all 5 native targets
    └── check                   # Full package verify, strict HeyX lint & heyon test suite
```

## 5-Route Waypost Bookstore API

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | JSON readiness & catalog count |
| `GET` | `/items` | JSON book catalog (supports `?category=Books\|Design\|Systems`) |
| `GET` | `/items/:id` | JSON single book detail |
| `POST` | `/items` | Validate & add a new book (`201 Created`) |
| `GET` | `/items/:id/view` | Clean HTML book page opened by scanning the TV `<QRCode>` |

## Quickstart

### 1. Restore Locked Packages

```sh
heyon package ensure --project . --locked
```

### 2. Run Automated Tests (UI, TV Focus, QRCode & Live 5-Route API Sync)

```sh
./bin/check
```

Or run each `heyon test` spec individually:

```sh
heyon test specs/bookshelf_ui_spec.hey
heyon test specs/bookstore_live_sync_spec.hey
```

### 3. Start the Local 5-Route Bookstore API Server

```sh
HEY_HOST=127.0.0.1 HEY_PORT=8080 heyon server/bookstore_api.hey
```

(Pass `HEY_HOST=0.0.0.0` when connecting physical devices on your LAN.)

### 4. Build & Launch All Targets

Each command delegates directly to the locked `hey_<platform>` package's official `tools/hey-native-adapter.sh`:

```sh
# Check local toolchain readiness
./bin/build-target macos doctor
./bin/build-target ios doctor
./bin/build-target tvos doctor
./bin/build-target android doctor
./bin/build-target android-tv doctor

# macOS desktop preview (.app)
./bin/build-target macos build
./bin/build-target macos run --origin http://127.0.0.1:8080

# iPhone / iPad Simulator (.app)
./bin/build-target ios build
./bin/build-target ios run --origin http://127.0.0.1:8080

# Apple TV (tvOS) Simulator (.app — 10-foot <Shelf> + Siri Remote focus + <QRCode>)
./bin/build-target tvos build
./bin/build-target tvos run --origin http://127.0.0.1:8080

# Android 16 Phone (.apk — 16 KB aligned ARM64 JNI, auto-maps 10.0.2.2:8080)
./bin/build-target android build
./bin/build-target android run --origin http://10.0.2.2:8080

# Google TV / Android TV (.apk — Leanback 10-foot <Shelf> + D-pad + <QRCode>)
./bin/build-target android-tv build
./bin/build-target android-tv run --origin http://10.0.2.2:8080
```

## License

Apache License 2.0 — see [`LICENSE`](LICENSE).
