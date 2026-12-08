# Contributing to FreeScout

For changes to FreeScout itself, follow the upstream [Development Guide][development]. It covers how to set up a local copy and how to submit changes. Upstream pull requests target `master`, not the `dist` branch shown by default in this fork.

## Check your changes

1. Set up a local development copy using the [Development Guide][development].
2. Run `phpcs` from the repository root to check PHP style. It reads the rules in [phpcs.xml](phpcs.xml).
3. Set up a separate test database. Follow the [MySQL workflow](.github/workflows/test.yml) or [PostgreSQL workflow](.github/workflows/test-pgsql.yml) to prepare it and run PHPUnit. Do not use a production database for tests.

When opening a pull request, explain what changed and how you tested it. If the change fixes an issue, link to it.

## Get help or report a problem

- For setup and usage questions, start with the upstream [documentation][docs].
- For bugs and feature requests about FreeScout itself, use the upstream [issue tracker][issues]. This fork does not have Issues enabled.
- For security vulnerabilities, use the private reporting channels in [SECURITY.md](SECURITY.md), not the public issue tracker.

[development]: https://github.com/freescout-help-desk/freescout/wiki/Development-Guide
[docs]: https://github.com/freescout-help-desk/freescout/wiki
[issues]: https://github.com/freescout-help-desk/freescout/issues
