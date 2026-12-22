# Changelog

## 5.2.0 - 2026-12-22

### Changed

- Requires `innmind/static-analysis:~2.1`

## 5.1.0 - 2026-08-09

### Changed

- Requires PHP `8.5`

## 5.0.0 - 2026-02-07

### Changed

- Requires PHP `8.4`
- Requires `innmind/filesystem:~9.0`

### Removed

- `Innmind\Graphviz\Edge\Shape` named constructors, use the cases directly

## 4.0.0 - 2025-04-18

### Added

- Support for `innmind/filesystem:~8.0`

### Changed

- Use more precise primitive types
- `Innmind\Graphviz\Attribute\Value` is now internal
- `Innmind\Graphviz\Node::attributes()` is now internal
- `Innmind\Graphviz\Node\Shape::attributes()` is now internal
- `Innmind\Graphviz\Graph::roots()` is now internal
- `Innmind\Graphviz\Graph::nodes()` is now internal
- `Innmind\Graphviz\Graph::attributes()` is now internal
- `Innmind\Graphviz\Edge::attributes()` is now internal

### Removed

- Support for `innmind/immutable:~4.0`
- `Innmind\Graphviz\Edge\Shape::open()`
- `Innmind\Graphviz\Edge\Shape::left()`
- `Innmind\Graphviz\Edge\Shape::right()`

### Fixed

- PHP `8.4` deprecations

## 3.4.0 - 2023-10-22

### Changed

- Requires `innmind/filesystem:~7.0`

## 3.3.0 - 2023-09-16

### Added

- Support for `innmind/immutable:~5.0`

### Removed

- Support for PHP `8.1`

## 3.2.0 - 2022-12-18

### Added

- Support for `innmind/filesystem:~6.0`
