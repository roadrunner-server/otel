# Changelog

## [6.0.3](https://github.com/roadrunner-server/otel/compare/v6.0.2...v6.0.3) (2026-12-29)


### Miscellaneous Chores

* **release:** prepare v6.0.3 release ([e461f19](https://github.com/roadrunner-server/otel/commit/e461f194666d88c52e7ad245c37c55e90e0f69cb))

## 6.0.2 (2026-12-23)

### 🎯 Core

- 📦 **Dependencies**: Update `google.golang.org/grpc` to `v1.86.0`, `github.com/grpc-ecosystem/grpc-gateway/v2` to `v2.35.0`, `github.com/cenkalti/backoff/v7` to `v7.1.0`, `go.opentelemetry.io/proto/otlp` to `v1.12.0`, `golang.org/x/net` to `v0.65.0`, and test dependencies.

## 6.0.1 (2026-12-10)

### 🎯 Core

- 🐛 **OpenTelemetry resource schema alignment**: Update `semconv` imports to `go.opentelemetry.io/otel/semconv/v1.45.0` so resource detection matches `go.opentelemetry.io/otel/sdk` `v1.48.0`. See [PR #127](https://github.com/roadrunner-server/otel/pull/127).
- 📦 **Dependencies**: Update OpenTelemetry packages (`otel`, `otel/sdk`, `otel/trace`, exporters, and `jaeger` propagator to `v1.48.0`; `otelhttp` to `v0.73.0`), `go.temporal.io/sdk` to `v1.53.0`, `roadrunner-server/context` to `v1.4.0`, and `roadrunner-server/errors` to `v1.6.0`.
