# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Require Ruby 3.3 or newer (previously 3.0).

### Fixed

- Including `SnFoil::Controller`, `SnFoil::Deserializer::JSON` or `SnFoil::Deserializer::JSONAPI` no longer prints `method redefined` warnings when Ruby runs with warnings enabled (`-w` or `$VERBOSE = true`).

## [1.1.4] - 2025-04-23

### Changed

- Require Ruby 3.0 or newer (previously 2.6). ([#3](https://github.com/limited-effort/snfoil-controller/pull/3))

## [1.1.3] - 2023-03-08

### Added

- `if:` and `unless:` options for deserializer `attribute`, `attributes`, `belongs_to`, `has_one` and `has_many`. Pass a method name as a Symbol, or a proc. It receives the input hash (for JSONAPI deserializers, the whole resource object with `id`, `attributes` and `relationships`), and the field is skipped when the condition fails.

## [1.1.2] - 2023-01-30

### Changed

- No longer depends on `jsonapi-serializer`. The gem never used it. Apps that relied on getting it through this gem need to add it to their own Gemfile.

### Fixed

- Deserializer attributes whose value is `false` are kept in the output. Previously any falsy value was dropped; now only `nil` is. ([#2](https://github.com/limited-effort/snfoil-controller/pull/2))

## [1.1.1] - 2022-08-08

### Changed

- Require Ruby 2.6 or newer (previously 2.7).
- Require `snfoil-context` 1.0.1 or newer, below 2.0 (previously `~> 1.0`).

## [1.1.0] - 2022-07-18

### Added

- `SnFoil::Controller#run_context` takes an optional method name as its first argument, for example `run_context(:elevate, **options)`. It overrides the `:context_action` and `:controller_action` options.

## [1.0.1] - 2022-05-18

### Added

- `namespace:` option for deserializer `attribute`, `attributes`, `belongs_to`, `has_one` and `has_many`, to read a value nested under the given keys (for example `attribute :rank, namespace: [:military_information]`).

### Fixed

- `SnFoil::Controller#run_context` builds the context with `new(entity: entity)` and passes the options to the context action. It previously passed the entity positionally and raised `ArgumentError`.
- `to_hash` and `to_h` on `SnFoil::Deserializer::JSON` and `SnFoil::Deserializer::JSONAPI` deserializers return the parsed result. They previously raised `#parse not implemented`, which also broke `SnFoil::Controller#deserialize` when no `deserialize` block or `deserialize_with` method was given.

## [1.0.0] - 2022-05-11

Initial release. ([#1](https://github.com/limited-effort/snfoil-controller/pull/1))

### Added

- `SnFoil::Controller`, a concern built on `SnFoil::Context` with `context`, `serializer`, `deserializer` and `endpoint` class methods. `endpoint` defines `setup_*` and `process_*` intervals and renders with the given block or `with:` method.
- `SnFoil::Controller#serialize`, `#deserialize` and `#run_context`.
- `SnFoil::Deserializer::JSON` and `SnFoil::Deserializer::JSONAPI`, with `attribute`, `attributes`, `belongs_to`, `has_one`, `has_many` and `key_transform`.
- Require Ruby 2.7 or newer, `activesupport` 5.2.6 or newer, `snfoil-context` 1.x and `jsonapi-serializer` `~> 2.2`.

### Known issues

- `SnFoil::Controller#run_context` raises `ArgumentError`.
- `to_hash` and `to_h` on deserializers raise `#parse not implemented`, so `SnFoil::Controller#deserialize` fails for a configured deserializer unless a `deserialize` block or `deserialize_with` method is given.

Both are fixed in 1.0.1.
