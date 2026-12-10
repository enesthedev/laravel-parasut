<p align="center">
  <img src=".github/assets/logo.svg" alt="laravel-parasut logo" width="160">
</p>

<h1 align="center">laravel-parasut</h1>

<p align="center">
  A Laravel client for the Paraşüt accounting API: contacts, sales invoices, e-archive and payments.
</p>

<p align="center">
  <a href="#status">Status</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#configuration">Configuration</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#development">Development</a> ·
  <a href="#license">License</a>
</p>

<p align="center">
  <a href="https://packagist.org/packages/enesthedev/laravel-parasut"><img src="https://img.shields.io/packagist/v/enesthedev/laravel-parasut.svg?style=flat-square" alt="Latest Version on Packagist"></a>
  <a href="https://github.com/enesthedev/laravel-parasut/actions?query=workflow%3Arun-tests+branch%3Amain"><img src="https://img.shields.io/github/actions/workflow/status/enesthedev/laravel-parasut/run-tests.yml?branch=main&label=tests&style=flat-square" alt="Tests"></a>
  <a href="https://github.com/enesthedev/laravel-parasut/actions?query=workflow%3A%22Fix+PHP+code+style+issues%22+branch%3Amain"><img src="https://img.shields.io/github/actions/workflow/status/enesthedev/laravel-parasut/fix-php-code-style-issues.yml?branch=main&label=code%20style&style=flat-square" alt="Code style"></a>
  <a href="https://packagist.org/packages/enesthedev/laravel-parasut"><img src="https://img.shields.io/packagist/dt/enesthedev/laravel-parasut.svg?style=flat-square" alt="Total Downloads"></a>
</p>

laravel-parasut wraps the Paraşüt v4 API in a small set of PHP classes. It signs in with the OAuth password grant, caches the access token, and sends your request bodies to the company endpoints configured for your account.

## Status

This package is a work in progress. What exists today:

- **Authentication:** OAuth password grant only. The token is cached in Laravel's `file` cache store until it expires.
- **Contacts:** list (paginated, with filters), look up by tax number, create.
- **Sales invoices:** create, send to e-archive, record a payment.

There are no typed request or response objects yet. Methods take the raw request body as an array and return Laravel's `Illuminate\Http\Client\Response`. Other Paraşüt resources and grant types are not covered.

## Requirements

| Dependency | Version |
|---|---|
| PHP | ^8.2 |
| Laravel (`illuminate/contracts`) | 10.x or 11.x |
| Paraşüt account | Client ID, client secret, username, password and company ID |

## Installation

```bash
composer require enesthedev/laravel-parasut
```

The service provider is registered through Laravel package discovery. Publish the config file with:

```bash
php artisan vendor:publish --tag="parasut-config"
```

## Configuration

Add your Paraşüt credentials to `.env`:

```dotenv
PARASUT_CLIENT_ID=
PARASUT_CLIENT_SECRET=
PARASUT_USERNAME=
PARASUT_PASSWORD=
PARASUT_COMPANY_ID=
PARASUT_REDIRECT_URL=urn:ietf:wg:oauth:2.0:oob
```

| Key | Env variable | Notes |
|---|---|---|
| `client_id` | `PARASUT_CLIENT_ID` | Required. |
| `client_secret` | `PARASUT_CLIENT_SECRET` | Required for the password grant. |
| `username` | `PARASUT_USERNAME` | Required for the password grant. |
| `password` | `PARASUT_PASSWORD` | Required for the password grant. |
| `company_id` | `PARASUT_COMPANY_ID` | Used in every endpoint, for example `/v4/{company_id}/contacts`. |
| `redirect_url` | `PARASUT_REDIRECT_URL` | Defaults to `urn:ietf:wg:oauth:2.0:oob`. |

A missing required value throws `Enes\Parasut\Exceptions\AuthorizationException` on the first API call, naming the env variable to set. Requests go to `https://api.parasut.com`.

## Usage

The service provider binds a `Parasut` instance to the container as `parasut`:

```php
$parasut = app('parasut');
```

### Contacts

```php
// GET /v4/{company_id}/contacts, page 1, 15 per page
$response = $parasut->contacts()->index();

// Extra query parameters are passed through
$response = $parasut->contacts()->index(2, 50, ['filter[tax_number]' => '1234567890']);

// First matching contact as an array, or null
$contact = $parasut->contacts()->isTaxNumberRegistered('1234567890');

// POST /v4/{company_id}/contacts
$response = $parasut->contacts()->create($payload);
```

### Invoices

```php
// POST /v4/{company_id}/sales_invoices
$response = $parasut->invoices()->create($payload);

// POST /v4/{company_id}/e_archives
$response = $parasut->invoices()->toEArchive($payload);

// POST /v4/{company_id}/sales_invoices/{id}/payments
$response = $parasut->invoices()->pay($invoiceId, $payload);
```

`$payload` is the request body exactly as the Paraşüt v4 API expects it; the package does not build or validate it.

### Errors

- `AuthorizationException`: a required credential is missing from the config.
- `Illuminate\Http\Client\RequestException`: the API answered with a 4xx or 5xx status, including a rejected token request (every request calls `throw()`).
- `ParasutHTTPException`: `isTaxNumberRegistered()` could not read the contact list.

## Development

Tests use Pest with Orchestra Testbench.

```bash
composer install
composer test            # run the test suite
composer test-coverage   # tests with coverage
composer analyse         # PHPStan (Larastan)
composer format          # Laravel Pint
```

See [CHANGELOG.md](CHANGELOG.md) for recent changes.

## License

MIT. See [LICENSE.md](LICENSE.md).
