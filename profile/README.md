# Natigen

Natigen builds tools for generating language bindings to native APIs. Use the CLI to run a language backend on your own API inputs, or start with a platform bindings repository if you want to call an operating-system API from your application.

## Generation tools

| Project | What it does |
| --- | --- |
| [Natigen CLI](https://github.com/natigen/natigen-cli) | The shared command-line entry point for running the Dart and Kotlin generation backends. Currently a scaffold: backend loading and generation are not implemented yet. |
| [Natigen Dart](https://github.com/natigen/natigen-dart) | The generation backend for Dart and Flutter bindings, including Dart FFI for native C APIs. |
| [Natigen Kotlin](https://github.com/natigen/natigen-kotlin) | Generates Kotlin/Native cinterop definitions or Java FFM bindings from C-compatible headers. |

## Platform bindings

| Project | What it does |
| --- | --- |
| [Natigen macOS Dart](https://github.com/natigen/natigen-macos-dart) | Modular Dart FFI bindings for public macOS frameworks, usable from Dart and Flutter on macOS. The first modules cover selected APIs, not entire frameworks. |
| [Natigen macOS Kotlin](https://github.com/natigen/natigen-macos-kotlin) | Gives Kotlin Multiplatform apps access to public macOS SDK APIs. It reuses Kotlin/Native platform libraries where available and generates bindings for gaps. |
| [Natigen Windows Kotlin](https://github.com/natigen/natigen-windows-kotlin) | Early work on Kotlin/Native (`mingwX64`) bindings for the Win32 API, generated with Natigen and its Kotlin backend. Windows runtime support has not yet been verified. |

## Examples

- [Natigen Examples Kotlin](https://github.com/natigen/natigen-examples-kotlin) is the companion repository for examples that use the macOS Kotlin bindings. Currently a scaffold with no examples yet.

## Quickstart

Start with [natigen-cli](https://github.com/natigen/natigen-cli#readme), the single command-line entry point for the backends. See each repository for supported APIs, setup instructions, and verification status.

## License

Natigen projects are licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

## Contributing and security

See [CONTRIBUTING.md](../CONTRIBUTING.md) for the contribution workflow and [SECURITY.md](../SECURITY.md) for reporting vulnerabilities.
