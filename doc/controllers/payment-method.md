# Payment Method

```php
$paymentMethodApi = $client->getPaymentMethodApi();
```

## Class Name

`PaymentMethodApi`

## Methods

* [Get Payment Methods](../../doc/controllers/payment-method.md#get-payment-methods)
* [Post Payment Method](../../doc/controllers/payment-method.md#post-payment-method)
* [Post Payment Method Token](../../doc/controllers/payment-method.md#post-payment-method-token)
* [Get Payment Method](../../doc/controllers/payment-method.md#get-payment-method)
* [Put Payment Method](../../doc/controllers/payment-method.md#put-payment-method)
* [Delete Payment Method](../../doc/controllers/payment-method.md#delete-payment-method)


# Get Payment Methods

```php
function getPaymentMethods(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array[]`.

## Example Usage

```php
$paymentMethodApi = $client->getPaymentMethodApi();
$apiResponse = $paymentMethodApi->getPaymentMethods();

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


# Post Payment Method

```php
function postPaymentMethod(array $body): ApiResponse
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

$paymentMethodApi = $client->getPaymentMethodApi();
$apiResponse = $paymentMethodApi->postPaymentMethod($body);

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


# Post Payment Method Token

```php
function postPaymentMethodToken(PostPaymentMethodTokenRequestBodyJson $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PostPaymentMethodTokenRequestBodyJson`](../../doc/models/post-payment-method-token-request-body-json.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = PostPaymentMethodTokenRequestBodyJsonBuilder::init()
    ->token('string')
    ->customerId('4d607326-71f7-4c23-b1ef-9856a6d63d5e')
    ->build();

$paymentMethodApi = $client->getPaymentMethodApi();
$apiResponse = $paymentMethodApi->postPaymentMethodToken($body);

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


# Get Payment Method

```php
function getPaymentMethod(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array`.

## Example Usage

```php
$id = '459dfb57-76e9-48d7-825d-880e0f366839';

$paymentMethodApi = $client->getPaymentMethodApi();
$apiResponse = $paymentMethodApi->getPaymentMethod($id);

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


# Put Payment Method

```php
function putPaymentMethod(string $id, ?array $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `body` | `?array` | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '443bed5d-301a-4a0e-b36a-a5ebf8845396';

$paymentMethodApi = $client->getPaymentMethodApi();
$apiResponse = $paymentMethodApi->putPaymentMethod($id);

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


# Delete Payment Method

```php
function deletePaymentMethod(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '5aeea92a-1645-4fd1-8e7b-f7c2be31545d';

$paymentMethodApi = $client->getPaymentMethodApi();
$apiResponse = $paymentMethodApi->deletePaymentMethod($id);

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

