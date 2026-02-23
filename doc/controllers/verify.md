# Verify

Card verification

```php
$verifyApi = $client->getVerifyApi();
```

## Class Name

`VerifyApi`

## Methods

* [Get Verifications](../../doc/controllers/verify.md#get-verifications)
* [Post Verification](../../doc/controllers/verify.md#post-verification)


# Get Verifications

```php
function getVerifications(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$verifyApi = $client->getVerifyApi();
$apiResponse = $verifyApi->getVerifications();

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


# Post Verification

```php
function postVerification(?PostVerificationRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`?PostVerificationRequestBodyJson`](../../doc/models/post-verification-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = PostVerificationRequestBodyJsonBuilder::init()
    ->paymentMethodId('3a64f5ce-e2f7-4809-991e-45ac6e95e0ab')
    ->build();

$verifyApi = $client->getVerifyApi();
$apiResponse = $verifyApi->postVerification($body);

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

