# Item

Item/product catalog management

```php
$itemApi = $client->getItemApi();
```

## Class Name

`ItemApi`

## Methods

* [Get Items](../../doc/controllers/item.md#get-items)
* [Post Item](../../doc/controllers/item.md#post-item)
* [Get Item Codes](../../doc/controllers/item.md#get-item-codes)
* [Get Item Categories](../../doc/controllers/item.md#get-item-categories)
* [Put Publish Bulk](../../doc/controllers/item.md#put-publish-bulk)
* [Put Unpublish Bulk](../../doc/controllers/item.md#put-unpublish-bulk)
* [Delete Item Bulk](../../doc/controllers/item.md#delete-item-bulk)
* [Get Item](../../doc/controllers/item.md#get-item)
* [Put Item](../../doc/controllers/item.md#put-item)
* [Delete Item](../../doc/controllers/item.md#delete-item)
* [Post Item Thumbnail](../../doc/controllers/item.md#post-item-thumbnail)
* [Put Item Increment](../../doc/controllers/item.md#put-item-increment)
* [Put Item Decrement](../../doc/controllers/item.md#put-item-decrement)


# Get Items

```php
function getItems(?int $page = null, ?int $perPage = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `?int` | Query, Optional | Page number for pagination |
| `perPage` | `?int` | Query, Optional | Number of items per page |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$page = 1;

$perPage = 10;

$itemApi = $client->getItemApi();
$apiResponse = $itemApi->getItems(
    $page,
    $perPage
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


# Post Item

```php
function postItem(array $body): ApiResponse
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

$itemApi = $client->getItemApi();
$apiResponse = $itemApi->postItem($body);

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


# Get Item Codes

```php
function getItemCodes(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$itemApi = $client->getItemApi();
$apiResponse = $itemApi->getItemCodes();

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


# Get Item Categories

```php
function getItemCategories(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$itemApi = $client->getItemApi();
$apiResponse = $itemApi->getItemCategories();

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


# Put Publish Bulk

```php
function putPublishBulk(?PutPublishBulkRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`?PutPublishBulkRequestBodyJson`](../../doc/models/put-publish-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = PutPublishBulkRequestBodyJsonBuilder::init()
    ->ids(
        [
            '57c6352a-aabf-4ead-9f60-cf7df39abdc9'
        ]
    )
    ->build();

$itemApi = $client->getItemApi();
$apiResponse = $itemApi->putPublishBulk($body);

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


# Put Unpublish Bulk

```php
function putUnpublishBulk(?PutUnpublishBulkRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`?PutUnpublishBulkRequestBodyJson`](../../doc/models/put-unpublish-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = PutUnpublishBulkRequestBodyJsonBuilder::init()
    ->ids(
        [
            'c6a05049-44fc-46ee-86ca-bb354bca4f45'
        ]
    )
    ->build();

$itemApi = $client->getItemApi();
$apiResponse = $itemApi->putUnpublishBulk($body);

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


# Delete Item Bulk

```php
function deleteItemBulk(?DeleteItemBulkRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`?DeleteItemBulkRequestBodyJson`](../../doc/models/delete-item-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = DeleteItemBulkRequestBodyJsonBuilder::init()
    ->ids(
        [
            '1d75b6bb-9353-4237-89b1-4a1e1a93b40a'
        ]
    )
    ->build();

$itemApi = $client->getItemApi();
$apiResponse = $itemApi->deleteItemBulk($body);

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


# Get Item

```php
function getItem(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'a81f05d3-2300-4479-af58-7c8f05fca455';

$itemApi = $client->getItemApi();
$apiResponse = $itemApi->getItem($id);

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


# Put Item

```php
function putItem(string $id, array $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `body` | `array` | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'b354c5c3-2419-4765-b26e-fb96b9d45232';

$body = ApiHelper::deserialize('{"key1":"val1","key2":"val2"}');

$itemApi = $client->getItemApi();
$apiResponse = $itemApi->putItem(
    $id,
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


# Delete Item

```php
function deleteItem(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'c55080d9-f2dd-4ccf-b48a-04c1ef52b877';

$itemApi = $client->getItemApi();
$apiResponse = $itemApi->deleteItem($id);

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


# Post Item Thumbnail

```php
function postItemThumbnail(string $id, ?FileWrapper $file = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `file` | `?FileWrapper` | Form, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'd0cdc89e-8e50-4234-a04d-6ca438ca9611';

$itemApi = $client->getItemApi();
$apiResponse = $itemApi->postItemThumbnail($id);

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


# Put Item Increment

```php
function putItemIncrement(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'e63c2153-0e5d-45fa-8b4e-0c4bce5361b8';

$itemApi = $client->getItemApi();
$apiResponse = $itemApi->putItemIncrement($id);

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


# Put Item Decrement

```php
function putItemDecrement(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '985a2b2a-9f48-4a0c-b0d7-ba0cfad70faf';

$itemApi = $client->getItemApi();
$apiResponse = $itemApi->putItemDecrement($id);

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

