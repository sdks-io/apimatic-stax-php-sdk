# Hello Sign

HelloSign e-signature integration

```php
$helloSignApi = $client->getHelloSignApi();
```

## Class Name

`HelloSignApi`

## Methods

* [Post Hello Sign Send Email](../../doc/controllers/hello-sign.md#post-hello-sign-send-email)
* [Get Hello Sign Templates](../../doc/controllers/hello-sign.md#get-hello-sign-templates)
* [Get Hello Sign Template](../../doc/controllers/hello-sign.md#get-hello-sign-template)
* [Post Hello Sign Signature Url](../../doc/controllers/hello-sign.md#post-hello-sign-signature-url)
* [Get Hello Sign Signatures](../../doc/controllers/hello-sign.md#get-hello-sign-signatures)


# Post Hello Sign Send Email

```php
function postHelloSignSendEmail(?array $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `?array` | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$helloSignApi = $client->getHelloSignApi();
$apiResponse = $helloSignApi->postHelloSignSendEmail();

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


# Get Hello Sign Templates

```php
function getHelloSignTemplates(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$helloSignApi = $client->getHelloSignApi();
$apiResponse = $helloSignApi->getHelloSignTemplates();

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


# Get Hello Sign Template

```php
function getHelloSignTemplate(string $templateId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `templateId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$templateId = 'string';

$helloSignApi = $client->getHelloSignApi();
$apiResponse = $helloSignApi->getHelloSignTemplate($templateId);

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


# Post Hello Sign Signature Url

```php
function postHelloSignSignatureUrl(string $templateId, ?array $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `templateId` | `string` | Template, Required | - |
| `body` | `?array` | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$templateId = 'string';

$helloSignApi = $client->getHelloSignApi();
$apiResponse = $helloSignApi->postHelloSignSignatureUrl($templateId);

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


# Get Hello Sign Signatures

```php
function getHelloSignSignatures(string $merchantId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$merchantId = '27b43713-39b9-41d7-93cf-d5919bd75de9';

$helloSignApi = $client->getHelloSignApi();
$apiResponse = $helloSignApi->getHelloSignSignatures($merchantId);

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

