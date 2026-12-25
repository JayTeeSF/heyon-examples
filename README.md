# Heyon & Waypost Official Examples (Apache-2.0)

Official example applications built with [Heyon](https://www.heyon.dev) and the Waypost web framework.

## Apps
- [`journal/`](./journal/) — Full-stack publishing & editing walkthrough app featured in the [Heyon & Waypost walkthrough video](https://www.heyon.dev/examples/) (supports SQLite, MySQL, and PostgreSQL).

## Run locally
```sh
cd journal
heyon package ensure
heyon build --release
./build/journal
```

Licensed under the [Apache License 2.0](./LICENSE). Copyright 2026–2027 JayTeeSF.
