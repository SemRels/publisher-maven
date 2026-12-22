# publisher-maven

[![Latest Release](https://img.shields.io/github/v/release/SemRels/publisher-maven?label=version&color=blue)](https://github.com/SemRels/publisher-maven/releases/latest)
[![CI](https://github.com/SemRels/publisher-maven/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/publisher-maven/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/publisher-maven)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/publisher-maven/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/publisher-maven)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/publisher-maven)](https://api.reuse.software/info/github.com/SemRels/publisher-maven)

Publishes one Maven project by invoking
`mvn --batch-mode --no-transfer-progress -f <pom> deploy`. Configure the
deployment destination and credentials using Maven's normal POM and
`settings.xml`; this plugin does not put credentials in command-line arguments.
Maven Central requires an appropriate Central publishing plugin configured in
the project.

This plugin is distributed as the standalone Go binary
`semrel-plugin-publisher-maven`. Semrel executes the binary as a subprocess,
provides plugin configuration through `SEMREL_PLUGIN_*` environment variables,
provides release context through `SEMREL_*` environment variables, reads
standard output, and treats exit code `0` as success and any non-zero exit code
as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

## Installation

```sh
semrel plugin install @semrel/publisher-maven
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/publisher-maven/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/publisher-maven:latest
```

The image contains only the plugin binary (distroless, no shell, Java or Maven),
so it cannot run `mvn`. Use the native binary with Maven installed on `PATH`, or
use the image as a base for your own image that adds a JDK and Maven.

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/publisher-maven:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/publisher-maven/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Configuration

```yaml
plugins:
  - uses: "@semrel/publisher-maven"
    phase: release
    args:
      pom: pom.xml
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `pom` | `SEMREL_PLUGIN_POM` | Optional | Path to the POM file passed to `mvn -f`. | `pom.xml` |

## Behavior

For safety, the POM must contain exactly one literal project version matching
the release version and one `artifactId`. Inherited or property-based versions
and multi-module projects are not supported. Maven and its configured build
plugins are responsible for packaging, signing and deploying. With
`SEMREL_DRY_RUN=true` the plugin validates the POM and prints the command
without running Maven or deploying anything.

## `SEMREL_*` release context used

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` | Release version; a leading `v` is removed. |
| `SEMREL_NEXT_VERSION` | Fallback for `SEMREL_VERSION` when that is empty. |
| `SEMREL_DRY_RUN` | Boolean (`true`/`false`); when true the command is previewed instead of executed. |

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/publishers/publisher-maven/
