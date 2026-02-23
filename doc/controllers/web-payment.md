# Web Payment

```php
$webPaymentApi = $client->getWebPaymentApi();
```

## Class Name

`WebPaymentApi`


# Post Web Payment Transaction

```php
function postWebPaymentTransaction(array $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `array` | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = ApiHelper::deserialize('{"key1":"val1","key2":"val2"}');

$webPaymentApi = $client->getWebPaymentApi();
$apiResponse = $webPaymentApi->postWebPaymentTransaction($body);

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

