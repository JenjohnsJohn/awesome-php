# awesome-php

Curated PHP packages, selection notes and a practical evaluation exercise.

**Developer preview · MIT**

## Selection guide

| Dependency | Use case | Installation starting point |
|---|---|---|
| [guzzlehttp/guzzle](https://packagist.org/packages/guzzlehttp/guzzle) | Send PSR compatible requests | `composer require guzzlehttp/guzzle` |
| [monolog/monolog](https://packagist.org/packages/monolog/monolog) | Route log messages | `composer require monolog/monolog` |
| [doctrine/orm](https://packagist.org/packages/doctrine/orm) | Map domain records | `composer require doctrine/orm` |
| [phpunit/phpunit](https://packagist.org/packages/phpunit/phpunit) | Run isolated assertions | `composer require phpunit/phpunit` |
| [nesbot/carbon](https://packagist.org/packages/nesbot/carbon) | Manipulate calendar times | `composer require nesbot/carbon` |
| [symfony/console](https://packagist.org/packages/symfony/console) | Build terminal commands | `composer require symfony/console` |

## Evaluation exercise

Generate reports across a daylight saving transition. Assert local day boundaries and compare with fixed 24 hour windows.

The [machine-readable list](packages.json) is a shortlist. Check the upstream release, license, platform support and setup steps before adopting. Replace version markers with a compatible release. The offline check validates structure only.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
