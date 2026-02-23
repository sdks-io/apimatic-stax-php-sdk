# Cache

```php
$cacheApi = $client->getCacheApi();
```

## Class Name

`CacheApi`


# Post Cache Test

```php
function postCacheTest(?PostCacheTestRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`?PostCacheTestRequestBodyJson`](../../doc/models/post-cache-test-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = PostCacheTestRequestBodyJsonBuilder::init()
    ->key('string')
    ->build();

$cacheApi = $client->getCacheApi();
$apiResponse = $cacheApi->postCacheTest($body);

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

