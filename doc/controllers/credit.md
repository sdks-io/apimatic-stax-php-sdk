# Credit

Credit operations

```php
$creditApi = $client->getCreditApi();
```

## Class Name

`CreditApi`


# Post Credit

```php
function postCredit(PostCreditRequestBodyJson $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PostCreditRequestBodyJson`](../../doc/models/post-credit-request-body-json.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = PostCreditRequestBodyJsonBuilder::init()
    ->paymentMethodId('c00a2852-cac9-48b2-ac7f-7a22243caae6')
    ->total(50)
    ->meta(ApiHelper::deserialize('{}'))
    ->build();

$creditApi = $client->getCreditApi();
$apiResponse = $creditApi->postCredit($body);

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

