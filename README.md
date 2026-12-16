# BlogLite ![main](https://github.com/g737a6b/php-blog/workflows/main/badge.svg)

PHP blog library.

## Installation

### Composer

The library requires PHP 8.3 or later.

Add a dependency to your project's `composer.json` file.

```json
{
	"require": {
		"g737a6b/php-blog": "*"
	}
}
```

## Development

### Install dependencies

```sh
docker run -it --rm -v "$(pwd):/app" composer/composer:2.11.4 install
```

### Run tests

CI checks the production install and runs PHPUnit on PHP 8.3, 8.4, 8.5 and 8.6.

Composer resolves dependencies for PHP 8.3.0 to keep the development tools compatible with the minimum supported version.

The test image installs `mbstring` for PHPUnit if the PHP image does not include it.

```sh
docker build -f .github/php-test.Dockerfile -t php-blog-test .github
docker run -it --rm -v "$(pwd):/app" -w /app php-blog-test ./vendor/bin/phpunit ./tests
```

### Format code

```sh
docker run -it --rm -v "$(pwd):/app" -w /app php:8.3-cli ./vendor/bin/php-cs-fixer fix ./src
```

## License

[The MIT License](http://opensource.org/licenses/MIT)

Copyright (c) 2019-2026 [Hiroyuki Suzuki](https://mofg-in-progress.com)
