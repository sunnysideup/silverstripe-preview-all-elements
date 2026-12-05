# Preview all eElemental Blocks

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-preview-all-elements.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-preview-all-elements)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-preview-all-elements/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-preview-all-elements/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-preview-all-elements/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-preview-all-elements?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/preview-all-elements/version)](https://packagist.org/packages/sunnysideup/preview-all-elements)
[![License](https://poser.pugx.org/sunnysideup/preview-all-elements/license)](https://packagist.org/packages/sunnysideup/preview-all-elements)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/preview-all-elements/d/monthly)](https://packagist.org/packages/sunnysideup/preview-all-elements)

## TL;DR

go to any page with elements and add the following get variables:
`?previewall=1&flush=all`. This only works in a `dev` and `test` environment.

By default it will load up to a max number of elements, sorted randomly.

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/preview-all-elements
```

### Configuration

In the `_config` folder you will find the `preview-all-elements.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `preview-all-elements.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions.
See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects.
Please contact us if you like to find out more: [www.sunnysideup.co.nz](https://www.sunnysideup.co.nz).
For example, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Looking for Silverstripe Modules?

To find other modules, please visit [ssmods.com](https://ssmods.com/).
