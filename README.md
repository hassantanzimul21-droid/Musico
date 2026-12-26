<div align="center">

# Musico

### A lightweight, open-source music player

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)](https://www.android.com/)
[![Language](https://img.shields.io/badge/Core-Rust-orange?logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Status](https://img.shields.io/badge/Status-Early%20Development-yellow)](#project-status)

**Simple listening. Lightweight by design.**

[Source archive](Musico-Android-Source.zip) · [Report a bug](https://github.com/hassantanzimul21-droid/Musico/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/hassantanzimul21-droid/Musico/issues/new?template=feature_request.yml)

</div>

---

## About

**Musico** is an open-source music player project focused on a lightweight experience. The project currently includes an Android application built with Kotlin/Gradle and a Rust core library.

The goal is to keep the app approachable, responsive, and easy for developers to inspect, build on, and contribute to.

## Project status

Musico is in **early development**. The source is currently published as an archive while the repository is being organized. APIs, features, and build instructions may change as development progresses.

> If you are exploring the code, start with the source archive and its included project README. A directly browsable source tree and verified build instructions will be added as the project is prepared for its first public development release.

## Source layout

The uploaded source archive contains this project structure:

```text
musico/
├── app/
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/musico/app/
│       │   └── MainActivity.kt
│       ├── cpp/
│       └── res/
├── rust-core/
│   ├── src/
│   │   └── lib.rs
│   └── Cargo.toml
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
└── README.md
```

The full source package is available here: **[Musico-Android-Source.zip](Musico-Android-Source.zip)**.

## Getting started

1. Download the [source archive](Musico-Android-Source.zip).
2. Extract it locally.
3. Open the extracted `musico` project in Android Studio.
4. Review the included project README and Gradle configuration before building.

Build requirements and exact setup steps will be documented after the project has been validated on a clean development environment.

## Technology

- **Android app:** Kotlin
- **Build system:** Gradle Kotlin DSL
- **Core library:** Rust

## Contributing

Contributions, bug reports, and thoughtful suggestions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

For bugs and ideas, use the repository's [Issues](https://github.com/hassantanzimul21-droid/Musico/issues).

## License

Musico is distributed under the [MIT License](LICENSE).

---

<div align="center">

**Made with care for music and open source.**

</div>
