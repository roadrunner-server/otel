# Changelog

## [6.0.2](https://github.com/roadrunner-server/otel/compare/v6.0.1...v6.0.2) (2026-12-23)


### Miscellaneous Chores

* **release:** prepare v6.0.2 release ([ffe74e4](https://github.com/roadrunner-server/otel/commit/ffe74e48b338c292a2f8eaa839d2a44ff84fc739))

## 6.0.1 (2026-12-10)

### 🎯 Core

- 🐛 **OpenTelemetry resource schema alignment**: Update `semconv` imports to `go.opentelemetry.io/otel/semconv/v1.45.0` so resource detection matches `go.opentelemetry.io/otel/sdk` `v1.48.0`. See [PR #127](https://github.com/roadrunner-server/otel/pull/127).
- 📦 **Dependencies**: Update OpenTelemetry packages (`otel`, `otel/sdk`, `otel/trace`, exporters, and `jaeger` propagator to `v1.48.0`; `otelhttp` to `v0.73.0`), `go.temporal.io/sdk` to `v1.53.0`, `roadrunner-server/context` to `v1.4.0`, and `roadrunner-server/errors` to `v1.6.0`.
