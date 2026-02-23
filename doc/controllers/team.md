# Team

Team/merchant management

```php
$teamApi = $client->getTeamApi();
```

## Class Name

`TeamApi`

## Methods

* [Get Team](../../doc/controllers/team.md#get-team)
* [Post Merchant](../../doc/controllers/team.md#post-merchant)
* [Put Merchant](../../doc/controllers/team.md#put-merchant)
* [Get Team Gateways](../../doc/controllers/team.md#get-team-gateways)
* [Get Mobile Reader Info](../../doc/controllers/team.md#get-mobile-reader-info)
* [Clone Merchant Team](../../doc/controllers/team.md#clone-merchant-team)
* [Put Notify Email](../../doc/controllers/team.md#put-notify-email)


# Get Team

```php
function getTeam(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array`.

## Example Usage

```php
$teamApi = $client->getTeamApi();
$apiResponse = $teamApi->getTeam();

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'array:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Post Merchant

```php
function postMerchant(array $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `array` | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array`.

## Example Usage

```php
$body = ApiHelper::deserialize('{"key1":"val1","key2":"val2"}');

$teamApi = $client->getTeamApi();
$apiResponse = $teamApi->postMerchant($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'array:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Put Merchant

```php
function putMerchant(array $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `array` | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array`.

## Example Usage

```php
$body = ApiHelper::deserialize('{"key1":"val1","key2":"val2"}');

$teamApi = $client->getTeamApi();
$apiResponse = $teamApi->putMerchant($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'array:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Get Team Gateways

```php
function getTeamGateways(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array[]`.

## Example Usage

```php
$teamApi = $client->getTeamApi();
$apiResponse = $teamApi->getTeamGateways();

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'array[]:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response

```
[
  null
]
```


# Get Mobile Reader Info

```php
function getMobileReaderInfo(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$teamApi = $client->getTeamApi();
$apiResponse = $teamApi->getMobileReaderInfo();

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'void:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Clone Merchant Team

```php
function cloneMerchantTeam(string $merchantId, ?array $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Template, Required | - |
| `body` | `?array` | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$merchantId = 'c037467a-154e-4398-adb3-08b3a1d7fc24';

$teamApi = $client->getTeamApi();
$apiResponse = $teamApi->cloneMerchantTeam($merchantId);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'void:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Put Notify Email

```php
function putNotifyEmail(string $notificationType, ?PutNotifyEmailRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `notificationType` | `string` | Template, Required | - |
| `body` | [`?PutNotifyEmailRequestBodyJson`](../../doc/models/put-notify-email-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$notificationType = 'string';

$body = PutNotifyEmailRequestBodyJsonBuilder::init()
    ->email('user@example.com')
    ->build();

$teamApi = $client->getTeamApi();
$apiResponse = $teamApi->putNotifyEmail(
    $notificationType,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'void:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

