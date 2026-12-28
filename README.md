# Blood project specifications

This repository contains four project specification templates adapted for the
pre-alpha [Blood programming language](https://github.com/anomalyco/blood):

- [APPLICATION.md](APPLICATION.md) — general Blood application
- [API.md](API.md) — API service
- [HYBRID.md](HYBRID.md) — combined server and client application
- [SERVER.md](SERVER.md) — server application

The templates use the `casjaysdev/blood:latest` build image. They direct
projects to Blood's TLS and cryptography packages where required and identify
those components as unaudited, consistent with Blood's current upstream
security status. Blood is pre-alpha, so its syntax, APIs, package manifests,
and target support can change. Check each template's upstream references
against the compiler version selected by the project.

The code blocks identified as pseudocode or behavioral examples are not
compilable Blood source. The templates specify project requirements; they are
not the Blood compiler, runtime, or upstream documentation.

## License

The specification documents in this repository are licensed under the MIT
License. See [LICENSE.md](LICENSE.md). A project created from these templates
must set and document its own source and binary licenses and preserve the
licenses and notices of its dependencies and bundled assets.

## Author

[casjay](https://github.com/casjay)
