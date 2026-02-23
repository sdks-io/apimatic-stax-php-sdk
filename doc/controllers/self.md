# Self

Current authenticated user operations

```php
$mSelfApi = $client->getMSelfApi();
```

## Class Name

`MSelfApi`

## Methods

* [Get Self Root](../../doc/controllers/self.md#get-self-root)
* [Get Self](../../doc/controllers/self.md#get-self)
* [Put Self User](../../doc/controllers/self.md#put-self-user)
* [Get Self List](../../doc/controllers/self.md#get-self-list)
* [Put Resend Email Verification](../../doc/controllers/self.md#put-resend-email-verification)
* [Put Acknowledgment](../../doc/controllers/self.md#put-acknowledgment)
* [Put Set Default Merchant](../../doc/controllers/self.md#put-set-default-merchant)
* [Put Self Merchant Option](../../doc/controllers/self.md#put-self-merchant-option)
* [Get Fee Statement Messages](../../doc/controllers/self.md#get-fee-statement-messages)
* [Get Saasquatch Token](../../doc/controllers/self.md#get-saasquatch-token)


# Get Self Root

```php
function getSelfRoot(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array`.

## Example Usage

```php
$mSelfApi = $client->getMSelfApi();
$apiResponse = $mSelfApi->getSelfRoot();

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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized - Invalid or missing authentication token | `ApiException` |


# Get Self

```php
function getSelf(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array`.

## Example Usage

```php
$mSelfApi = $client->getMSelfApi();
$apiResponse = $mSelfApi->getSelf();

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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized - Invalid or missing authentication token | `ApiException` |


# Put Self User

```php
function putSelfUser(array $body): ApiResponse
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

$mSelfApi = $client->getMSelfApi();
$apiResponse = $mSelfApi->putSelfUser($body);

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


# Get Self List

```php
function getSelfList(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array[]`.

## Example Usage

```php
$mSelfApi = $client->getMSelfApi();
$apiResponse = $mSelfApi->getSelfList();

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


# Put Resend Email Verification

```php
function putResendEmailVerification(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$mSelfApi = $client->getMSelfApi();
$apiResponse = $mSelfApi->putResendEmailVerification();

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


# Put Acknowledgment

```php
function putAcknowledgment(string $key): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$key = 'string';

$mSelfApi = $client->getMSelfApi();
$apiResponse = $mSelfApi->putAcknowledgment($key);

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


# Put Set Default Merchant

```php
function putSetDefaultMerchant(PutSetDefaultMerchantRequestBodyJson $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PutSetDefaultMerchantRequestBodyJson`](../../doc/models/put-set-default-merchant-request-body-json.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = PutSetDefaultMerchantRequestBodyJsonBuilder::init()
    ->merchantId('195b4ff0-2c81-45b0-b052-698ee00a5291')
    ->build();

$mSelfApi = $client->getMSelfApi();
$apiResponse = $mSelfApi->putSetDefaultMerchant($body);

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


# Put Self Merchant Option

```php
function putSelfMerchantOption(string $option, ?array $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `option` | `string` | Template, Required | - |
| `body` | `?array` | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$option = 'string';

$mSelfApi = $client->getMSelfApi();
$apiResponse = $mSelfApi->putSelfMerchantOption($option);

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


# Get Fee Statement Messages

```php
function getFeeStatementMessages(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array[]`.

## Example Usage

```php
$mSelfApi = $client->getMSelfApi();
$apiResponse = $mSelfApi->getFeeStatementMessages();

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


# Get Saasquatch Token

```php
function getSaasquatchToken(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$mSelfApi = $client->getMSelfApi();
$apiResponse = $mSelfApi->getSaasquatchToken();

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

