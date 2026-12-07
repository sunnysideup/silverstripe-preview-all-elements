# Breaking changes: 5 -> main

Compared: `5` (184e346) -> `main` (2d9c9b3), generated 2026-12-07.

## Summary

The `main` branch requires Silverstripe framework 6 and admin 3, so it can no longer be installed on Silverstripe 5 projects.

## Breaking changes

### Composer

- `silverstripe/framework` constraint changed from `^5.0` to `^6.3.10`. Sites on Silverstripe 5 cannot install this branch. Upgrade the project to Silverstripe 6 first.
- `silverstripe/admin` constraint changed from `^2.0` to `^3.0`. Upgrade admin along with the framework.
- The `require-dev` packages were removed (`sunnysideup/sswebpack_engine_only`, `silverleague/ideannotator`, `phpunit/phpunit`, `squizlabs/php_codesniffer`, `silverstripe/standards`, `phpstan/extension-installer`). Projects that relied on this module to pull in these dev tools must require them directly.
