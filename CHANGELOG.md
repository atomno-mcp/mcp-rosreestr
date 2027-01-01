# Changelog

All notable changes to `atomno-mcp-rosreestr` are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
the project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- Project skeleton: `pyproject.toml`, FastMCP server, NSPD/PKK upstream
  client, persistent SQLite cache, Pydantic v2 schemas, error hierarchy.
- Tools: `lookup_by_cadastral`, `lookup_by_address`, `lookup_by_coords`,
  `get_cadastral_value`.
- CLI: `mcp-rosreestr` (stdio), `mcp-rosreestr doctor` for health-check.
- Tests: pytest + respx HTTP mocks.

## [0.1.8] — 2027-01-01

### Fixed

- В описании отделили установку клиента от получения сведений. Программный доступ к данным Росреестра не подтверждён. Ссылку на карту НСПД для ручной сверки перенесли в начало инструкции.

## [0.1.7] — 2026-12-02

### Fixed
- Поиск по адресу и координатам различает сбой проверки TLS, отказ источника и нечитаемый ответ. Пустая выдача означает успешный ответ без совпадений.
- Если НСПД не ответила, поиск по кадастровому номеру сохраняет причину сбоя при пустом ответе ПКК.

## [0.1.1] — 2026-07-06

### Changed

- Брендинг PyPI и публичной документации: `atomno-labs` → `Atomno` / `atomno-mcp`
  (copyright, контактные URL, User-Agent).

## [0.1.0] — 2026-07-06

[0.1.8]: https://github.com/atomno-mcp/mcp-rosreestr/releases/tag/v0.1.8
[0.1.7]: https://github.com/atomno-mcp/mcp-rosreestr/compare/v0.1.6...v0.1.7
