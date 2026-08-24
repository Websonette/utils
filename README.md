# Websonette Utils

Small, dependency-light utilities for recurring work with text, numbers, URLs, links, dates, and time in PHP applications.

> The package is currently being prepared and does not have a stable public API yet.

## Scope

The package is intended for focused, deterministic helpers that are useful across multiple projects, including:

- text normalization and transformation;
- number parsing and formatting helpers;
- URL and link manipulation;
- date, time, and duration helpers.

Application-specific behavior, framework integrations, domain rules, and unrelated convenience methods do not belong in this package. A utility should have a clear contract and automated tests before becoming part of the public API.

## Installation

The package is not published yet. After the first stable release it will be installable through Composer:

```bash
composer require websonette/utils
```

## Development

Run all checks exposed by the package:

```bash
composer test
```

The package follows the organization-wide [contribution guidelines](https://github.com/Websonette/.github/blob/main/CONTRIBUTING.md) and [CI contract](https://github.com/Websonette/.github/blob/main/docs/CI.md).

## License

Websonette Utils is licensed under the MIT License.

