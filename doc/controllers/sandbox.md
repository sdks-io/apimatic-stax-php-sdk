# Sandbox

```php
$sandboxApi = $client->getSandboxApi();
```

## Class Name

`SandboxApi`

## Methods

* [Post Quick Demo](../../doc/controllers/sandbox.md#post-quick-demo)
* [Post Sandbox](../../doc/controllers/sandbox.md#post-sandbox)


# Post Quick Demo

```php
function postQuickDemo(?array $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `?array` | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$sandboxApi = $client->getSandboxApi();
$apiResponse = $sandboxApi->postQuickDemo();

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


# Post Sandbox

```php
function postSandbox(?array $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `?array` | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$sandboxApi = $client->getSandboxApi();
$apiResponse = $sandboxApi->postSandbox();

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

