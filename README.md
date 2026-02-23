
# Getting Started with Stax (FattMerchant) API

## Introduction

API specification auto-generated from Laravel route definitions.
Base URL: https://apiprod.fattlabs.com
All routes require JWT authentication unless otherwise noted.

## Install the Package

Run the following command to install the package and automatically add the dependency to your composer.json file:

```bash
composer require "sdksio/apimatic-stax-sdk:0.0.2"
```

Or add it to the composer.json file manually as given below:

```json
"require": {
    "sdksio/apimatic-stax-sdk": "0.0.2"
}
```

You can also view the package at:
https://packagist.org/packages/sdksio/apimatic-stax-sdk#0.0.2

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `30` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| loggingConfiguration | [`LoggingConfigurationBuilder`](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| bearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

```php
use StaxFattMerchantApiLib\Logging\LoggingConfigurationBuilder;
use StaxFattMerchantApiLib\Logging\RequestLoggingConfigurationBuilder;
use StaxFattMerchantApiLib\Logging\ResponseLoggingConfigurationBuilder;
use Psr\Log\LogLevel;
use StaxFattMerchantApiLib\Environment;
use StaxFattMerchantApiLib\Authentication\BearerAuthCredentialsBuilder;
use StaxFattMerchantApiLib\StaxFattMerchantApiClientBuilder;

$client = StaxFattMerchantApiClientBuilder::init()
    ->bearerAuthCredentials(
        BearerAuthCredentialsBuilder::init(
            'AccessToken'
        )
    )
    ->environment(Environment::PRODUCTION)
    ->loggingConfiguration(
        LoggingConfigurationBuilder::init()
            ->level(LogLevel::INFO)
            ->requestConfiguration(RequestLoggingConfigurationBuilder::init()->body(true))
            ->responseConfiguration(ResponseLoggingConfigurationBuilder::init()->headers(true))
    )
    ->build();
```

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** Production |
| ENVIRONMENT2 | Development |

## Authorization

This API uses the following authentication schemes.

* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Team Users](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/team-users.md)
* [Team API Keys](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/team-api-keys.md)
* [Team Options](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/team-options.md)
* [Team Registration](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/team-registration.md)
* [Team Funding Accounts](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/team-funding-accounts.md)
* [Invoice Schedule](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/invoice-schedule.md)
* [Dispute File](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/dispute-file.md)
* [Payment Method](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/payment-method.md)
* [Merchant Admin](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/merchant-admin.md)
* [User Admin](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/user-admin.md)
* [Web Payment](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/web-payment.md)
* [Self](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/self.md)
* [Team](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/team.md)
* [Webhook](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/webhook.md)
* [Transaction](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/transaction.md)
* [Invoice](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/invoice.md)
* [Customer](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/customer.md)
* [Item](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/item.md)
* [File](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/file.md)
* [Integration](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/integration.md)
* [Hello Sign](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/hello-sign.md)
* [Reporting](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/reporting.md)
* [Charge](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/charge.md)
* [Credit](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/credit.md)
* [Verify](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/verify.md)
* [Terminal](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/terminal.md)
* [Sandbox](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/sandbox.md)
* [Cache](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/controllers/cache.md)

## SDK Infrastructure

### Configuration

* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/proxy-configuration-builder.md)
* [LoggingConfigurationBuilder](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/logging-configuration-builder.md)
* [RequestLoggingConfigurationBuilder](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/request-logging-configuration-builder.md)
* [ResponseLoggingConfigurationBuilder](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/response-logging-configuration-builder.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/http-request.md)

### Utilities

* [FileWrapper](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/file-wrapper.md)
* [ApiResponse](https://www.github.com/sdks-io/apimatic-stax-php-sdk/tree/0.0.2/doc/api-response.md)

