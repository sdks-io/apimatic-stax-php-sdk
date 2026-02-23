# Team API Keys

```php
$teamApiKeysApi = $client->getTeamApiKeysApi();
```

## Class Name

`TeamApiKeysApi`

## Methods

* [Get Ephemeral Token Root](../../doc/controllers/team-api-keys.md#get-ephemeral-token-root)
* [Get Team Api Keys](../../doc/controllers/team-api-keys.md#get-team-api-keys)
* [Post Team Api Key](../../doc/controllers/team-api-keys.md#post-team-api-key)
* [Get Ephemeral Token](../../doc/controllers/team-api-keys.md#get-ephemeral-token)
* [Get Team Api Key](../../doc/controllers/team-api-keys.md#get-team-api-key)
* [Put Team Api Key](../../doc/controllers/team-api-keys.md#put-team-api-key)
* [Delete Team Api Key](../../doc/controllers/team-api-keys.md#delete-team-api-key)


# Get Ephemeral Token Root

```php
function getEphemeralTokenRoot(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetEphemeralTokenRootResponse200Json`](../../doc/models/get-ephemeral-token-root-response-200-json.md).

## Example Usage

```php
$teamApiKeysApi = $client->getTeamApiKeysApi();
$apiResponse = $teamApiKeysApi->getEphemeralTokenRoot();

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetEphemeralTokenRootResponse200Json:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Get Team Api Keys

```php
function getTeamApiKeys(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array[]`.

## Example Usage

```php
$teamApiKeysApi = $client->getTeamApiKeysApi();
$apiResponse = $teamApiKeysApi->getTeamApiKeys();

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'array[]:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response

```
[
  null
]
```


# Post Team Api Key

```php
function postTeamApiKey(array $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `array` | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array`.

## Example Usage

```php
$body = ApiHelper::deserialize('{"key1":"val1","key2":"val2"}');

$teamApiKeysApi = $client->getTeamApiKeysApi();
$apiResponse = $teamApiKeysApi->postTeamApiKey($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'array:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Get Ephemeral Token

```php
function getEphemeralToken(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetEphemeralTokenResponse200Json`](../../doc/models/get-ephemeral-token-response-200-json.md).

## Example Usage

```php
$teamApiKeysApi = $client->getTeamApiKeysApi();
$apiResponse = $teamApiKeysApi->getEphemeralToken();

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetEphemeralTokenResponse200Json:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Get Team Api Key

```php
function getTeamApiKey(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array`.

## Example Usage

```php
$id = '9d376b36-5830-4223-a19b-63332e894b5b';

$teamApiKeysApi = $client->getTeamApiKeysApi();
$apiResponse = $teamApiKeysApi->getTeamApiKey($id);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'array:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Put Team Api Key

```php
function putTeamApiKey(string $id, array $body): ApiResponse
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
$id = '582f3004-6e54-4af8-b3ed-dfd3a7d5cb2a';

$body = ApiHelper::deserialize('{"key1":"val1","key2":"val2"}');

$teamApiKeysApi = $client->getTeamApiKeysApi();
$apiResponse = $teamApiKeysApi->putTeamApiKey(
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


# Delete Team Api Key

```php
function deleteTeamApiKey(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '9ab156f0-7b75-47f5-85fc-0800e7eaefb3';

$teamApiKeysApi = $client->getTeamApiKeysApi();
$apiResponse = $teamApiKeysApi->deleteTeamApiKey($id);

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

