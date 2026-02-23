# Dispute File

```php
$disputeFileApi = $client->getDisputeFileApi();
```

## Class Name

`DisputeFileApi`

## Methods

* [Post Dispute File](../../doc/controllers/dispute-file.md#post-dispute-file)
* [Delete Dispute File](../../doc/controllers/dispute-file.md#delete-dispute-file)


# Post Dispute File

```php
function postDisputeFile(?FileWrapper $file = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `file` | `?FileWrapper` | Form, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$disputeFileApi = $client->getDisputeFileApi();
$apiResponse = $disputeFileApi->postDisputeFile();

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


# Delete Dispute File

```php
function deleteDisputeFile(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '82163d6a-fd6c-448d-a6b5-faf4fb5fb262';

$disputeFileApi = $client->getDisputeFileApi();
$apiResponse = $disputeFileApi->deleteDisputeFile($id);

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

