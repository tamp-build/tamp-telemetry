# Changelog

All notable changes to **Tamp.Telemetry** are recorded here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [SemVer](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0] - 2026-12-23 - metrics no longer lost on a `/v1/traces` endpoint; OpenTelemetry 1.22

### Fixed

- **An OTLP endpoint that ends in `/v1/traces` no longer loses every metric** ([#22](https://github.com/tamp-build/tamp-telemetry/issues/22)). One endpoint serves both signals, and the signal path was appended unless the URL already ended in *that signal's* path. So with `https://otel.example.com/v1/traces`, the form this README and the XML docs showed, traces went to `/v1/traces` and metrics went to `/v1/traces/v1/metrics`. The exporter does not throw on a failed export, so nothing in the build output said so.

  **If you used a `/v1/traces` endpoint with 0.1.2 through 0.2.1 over OTLP/HTTP, your `tamp.builds.*`, `tamp.targets.*` and `tamp.commands.*` metrics were not delivered.** Traces were. gRPC was not affected.

  The endpoint is now always read as a base URL, as the OpenTelemetry specification defines `OTEL_EXPORTER_OTLP_ENDPOINT`: a trailing `/v1/traces`, `/v1/metrics` or `/v1/logs`, with or without a trailing slash, is removed before each signal's own path is appended. A base URL (`https://otel.example.com`, `https://otel.example.com/otlp`) behaves as before, so no configuration has to change. A trailing slash after the signal path (`…/v1/traces/`) used to send traces to `/v1/traces/v1/traces`; that is fixed by the same change.

  The README and XML-doc examples now show a base URL.

### Changed

- **Depends on OpenTelemetry 1.22.0** (was 1.15.3): `OpenTelemetry` and `OpenTelemetry.Exporter.OpenTelemetryProtocol`. A project that pins either below 1.22.0 itself gets a package downgrade error (NU1605) on restore; raise the pin or drop it. The endpoint tests above read the exporter's real requests off a socket, so the URL handling is checked against 1.22.0.

- Built against Tamp 1.21.2 (was 1.21.1). Nothing in this package's behaviour changes with it.

No API change.

## [0.2.1] - 2026-12-09 - tamp-beacon references removed

### Changed

- **The package no longer points at `tamp-beacon`, which is retired** ([#11](https://github.com/tamp-build/tamp-telemetry/pull/11); tamp ADR 0028). Beacon is gone from the nuget.org description and from the README's backend list. Nothing changes at runtime: Tamp.Telemetry never depended on beacon and exports to any OTLP endpoint. Also fixes the `openteleemetry` typo in the description.
- **Dependencies brought to current** ([#10](https://github.com/tamp-build/tamp-telemetry/pull/10)): the test stack, SourceLink and the Tamp core pin.

### Internal

- GitHub Actions pinned to commit SHAs ([#9](https://github.com/tamp-build/tamp-telemetry/pull/9)); repository wired into SonarQube Cloud ([#8](https://github.com/tamp-build/tamp-telemetry/pull/8)); the README no longer lists end-of-life target frameworks ([#7](https://github.com/tamp-build/tamp-telemetry/pull/7)).

## [0.2.0] - 2026-11-20 - .NET 11 in, .NET 8 and .NET 9 out

### Changed

- **Multi-targets `net10.0;net11.0`** instead of `net8.0;net9.0;net10.0` ([ADR 0015](https://github.com/tamp-build/tamp/blob/main/docs/adr/0015-target-framework-strategy.md)). .NET 11 shipped 2026-11-10 and .NET 8 and .NET 9 reached end of support the same day; the rule is to add a TFM the day a release ships and drop one the day Microsoft ends its support. `global.json` pins SDK 11.0.100.

  **If you target `net8.0` or `net9.0`, stay on the previous version** — this one carries no assets your project can resolve.

- **`Tamp.*` pinned to 1.21.0**, which carries a SARIF fix worth knowing about if this project's output is read as evidence: before 1.21.0, a SARIF result whose scanner omitted `level` was read as `none` — the least severe value — instead of the declared `warning`, on every runtime before net11 ([tamp#166](https://github.com/tamp-build/tamp/issues/166)).

- **Publishing moved to nuget.org trusted publishing (OIDC).** The `tamp_nuget_api_key` org secret expired 2026-11-01 along with every other pre-2026-08-17 nuget.org key. The publish job now mints a short-lived key from its own OIDC token, so there is no long-lived credential to rotate or leak.

## [0.1.3] — 2026-09-27

### Added

- Package now ships XML documentation files (`.xml`) alongside the assembly, so consumers get IntelliSense and API docs. (Mirrors [tamp-build/tamp#3](https://github.com/tamp-build/tamp/pull/50).)


## [0.1.2] — 2026-05-16

Covers both silent-data-loss fixes against 0.1.0 / 0.1.1. The TAM-216 fix
shipped earlier as `Tamp.Telemetry 0.1.1` via an untagged workflow_dispatch
release ; 0.1.2 is the first version with TAM-217 and is the recommended
upgrade for every adopter on 0.1.x.

### Fixed

- **TAM-217 — OTLP exporter sent traces to `/` instead of `/v1/traces`.**
  Tamp.Telemetry sets `OtlpExporterOptions.Endpoint` explicitly, which
  causes the OpenTelemetry .NET SDK to leave `AppendSignalPathToEndpoint`
  at its default `false` — the SDK treats the URL as already-per-signal
  and ships every batch to the root of the configured endpoint. Adopters
  passing `OTEL_EXPORTER_OTLP_ENDPOINT=https://otel.x.com` (the OTel-spec
  base-URL convention) had every export request go to
  `POST https://otel.x.com/` instead of `POST https://otel.x.com/v1/traces`.
  Most OTel receivers return 404 on `/`; tamp-beacon's SPA fallback
  returned 200 + HTML, silently swallowing every trace since 0.1.0.
  Force `AppendSignalPathToEndpoint = true` for HTTP exports; gRPC is
  unaffected (no path append on the gRPC wire). New
  `OtlpEndpointPathTests` spin up an in-process TCP listener and assert
  the first HTTP request line starts with `POST /v1/traces`.

- **TAM-216 — Target + Command spans were never exported.** Tamp.Core
  emits build telemetry on three `ActivitySource`s
  (`Tamp.Build`, `Tamp.Build.Targets`, `Tamp.Build.Commands`), but
  `TampTelemetry.cs` only subscribed two — and one of them was a typo
  (`Tamp.Targets` instead of `Tamp.Build.Targets`). The net effect:
  only the top-level Build span landed at the OTLP endpoint; the
  per-target and per-command spans (which carry the duration / GC /
  CPU-time signal the dashboards roll up) were silently dropped.
  Subscribed source list is now `Tamp.Build`, `Tamp.Build.Targets`,
  `Tamp.Build.Commands` — matches `Tamp.Core/Diagnostics/TampDiagnostics.cs`.
  Tripwire test now asserts the constant values match the documented
  contract so a future rename surfaces as a CI failure rather than as
  silently-missing telemetry.

## [0.1.0] — 2026-05 — initial release

### Added

OpenTelemetry emit-side bridge for Tamp builds. Wraps the
`OpenTelemetry.Exporter.OpenTelemetryProtocol` SDK setup as a one-call
adopter surface; auto-registers `Tamp.Core`'s existing ActivitySources
(`Tamp.Build`, `Tamp.Build.Targets`, `Tamp.Build.Commands`) + the
`Tamp.Build` Meter.

- **`TampTelemetry.Configure(Action<TampTelemetryOptions>)`** — fluent
  setup; returns `IDisposable` for flush-on-exit. Use when configuration
  comes from `[Parameter]` / `[Secret]` build-script state.
- **`TampTelemetry.FromEnvironment()`** — reads the canonical OpenTelemetry
  environment variables (`OTEL_EXPORTER_OTLP_ENDPOINT`,
  `OTEL_EXPORTER_OTLP_HEADERS`, `OTEL_EXPORTER_OTLP_PROTOCOL`,
  `OTEL_SERVICE_NAME`, `OTEL_SERVICE_VERSION`). The canonical CI shape —
  CI vendor supplies the env, build code stays vendor-neutral.
- **`TampTelemetryOptions`** — fluent options: `SetOtlpEndpoint`,
  `SetOtlpHeaders`, `SetProtocol` (`HttpProtobuf` / `Grpc`),
  `SetServiceName`, `SetServiceVersion`, `SetServiceInstanceId`,
  `AddResourceAttribute`.
- **Default resource attributes** — every span + metric carries
  `host.name`, `host.arch`, `os.type`, `ci.vendor`. CI vendor detection
  mirrors `Tamp.Core`'s heuristic for GitHub Actions / Azure DevOps /
  GitLab CI / Buildkite / TeamCity / CircleCI / AppVeyor / Travis /
  Jenkins / generic-CI / local.
- **No-endpoint mode** — when no OTLP endpoint is configured (typical
  local-dev case with `FromEnvironment()`), the SDK is configured WITHOUT
  an exporter. Same build code path local + CI; telemetry only emits when
  the env is wired.

### Why

Decouple Tamp.Core (build framework) from OpenTelemetry (a heavy
transitive dependency adopters opt into). Tamp.Core emits via
`ActivitySource` per ADR 0018; Tamp.Telemetry is the bridge that wires
those sources into the OTLP wire protocol. Adopters who don't want
telemetry don't take the dep; adopters who want it add a single
PackageReference.

Companion to the eventual [tamp-beacon](https://github.com/tamp-build/tamp-beacon)
self-hosted receiver, but vendor-neutral by design — points at any OTLP
endpoint (Honeycomb, Grafana, Jaeger, Datadog, tamp-beacon, etc.).

### Pinned dependencies

- OpenTelemetry 1.15.3 (matches the current safe-version line; older
  builds had CVEs in 1.10.0)
- Tamp.Core >= 1.7.0

### Tests

30 unit tests (3 TFMs × 10 cases each) covering: fluent options surface,
chaining contract, validation (empty endpoint / service name / resource
key rejected), `FromEnvironment` env-var parsing (endpoint /
service-name / case-insensitive protocol), `ActivitySource`
subscription (Tamp.Build + Tamp.Targets register; unrelated source does
not), constant-name tripwire (`Tamp.Build` / `Tamp.Targets` /
`Tamp.Build` meter), Dispose idempotency.

### Deferred to 0.2.0

- Secret-aware Activity tag redaction (`TraceProcessor` that filters tag
  values against a registered-secret list — defense in depth)
- `build_id` correlation with `Tamp.Core` 1.9.0's `--reporter=json`
  NDJSON output

### Deferred to 0.3.0

- Bundled OTLP receiver auto-installer (out of scope — telemetry
  destination is the adopter's choice; we don't ship one)
