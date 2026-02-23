# Terminal

Terminal signature operations

```php
$terminalApi = $client->getTerminalApi();
```

## Class Name

`TerminalApi`

## Methods

* [Post Terminal Signature](../../doc/controllers/terminal.md#post-terminal-signature)
* [Get Terminal Signature](../../doc/controllers/terminal.md#get-terminal-signature)
* [Put Terminal Signature](../../doc/controllers/terminal.md#put-terminal-signature)


# Post Terminal Signature

```php
function postTerminalSignature(PostTerminalSignatureRequestBodyJson $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PostTerminalSignatureRequestBodyJson`](../../doc/models/post-terminal-signature-request-body-json.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = PostTerminalSignatureRequestBodyJsonBuilder::init()
    ->signature('string')
    ->transactionId('2b27b12d-62c9-4de8-837c-b2d3152f887b')
    ->build();

$terminalApi = $client->getTerminalApi();
$apiResponse = $terminalApi->postTerminalSignature($body);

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


# Get Terminal Signature

```php
function getTerminalSignature(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'fb540612-06e6-42d6-ad42-ace30430040e';

$terminalApi = $client->getTerminalApi();
$apiResponse = $terminalApi->getTerminalSignature($id);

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


# Put Terminal Signature

```php
function putTerminalSignature(string $id, ?PutTerminalSignatureRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `body` | [`?PutTerminalSignatureRequestBodyJson`](../../doc/models/put-terminal-signature-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'e185fda8-bda6-444c-8345-b9916317daed';

$body = PutTerminalSignatureRequestBodyJsonBuilder::init()
    ->signature('string')
    ->build();

$terminalApi = $client->getTerminalApi();
$apiResponse = $terminalApi->putTerminalSignature(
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

