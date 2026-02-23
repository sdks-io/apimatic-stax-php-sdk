# File

File management

```php
$fileApi = $client->getFileApi();
```

## Class Name

`FileApi`

## Methods

* [Get Files](../../doc/controllers/file.md#get-files)
* [Post File](../../doc/controllers/file.md#post-file)
* [Get File Tags](../../doc/controllers/file.md#get-file-tags)
* [Get File](../../doc/controllers/file.md#get-file)
* [Put File](../../doc/controllers/file.md#put-file)
* [Delete File](../../doc/controllers/file.md#delete-file)


# Get Files

```php
function getFiles(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$fileApi = $client->getFileApi();
$apiResponse = $fileApi->getFiles();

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


# Post File

```php
function postFile(?FileWrapper $file = null, ?string $tag = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `file` | `?FileWrapper` | Form, Optional | - |
| `tag` | `?string` | Form, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$tag = 'string';

$fileApi = $client->getFileApi();
$apiResponse = $fileApi->postFile(
    null,
    $tag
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


# Get File Tags

```php
function getFileTags(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$fileApi = $client->getFileApi();
$apiResponse = $fileApi->getFileTags();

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


# Get File

```php
function getFile(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'dd3c3b8c-5e0e-41ac-95be-dc0a109c6df0';

$fileApi = $client->getFileApi();
$apiResponse = $fileApi->getFile($id);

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


# Put File

```php
function putFile(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'c5cb4536-371a-4267-8b35-d4657799c4d4';

$fileApi = $client->getFileApi();
$apiResponse = $fileApi->putFile($id);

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


# Delete File

```php
function deleteFile(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '8c88111b-bb59-444a-b21c-0808b5858d1b';

$fileApi = $client->getFileApi();
$apiResponse = $fileApi->deleteFile($id);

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

