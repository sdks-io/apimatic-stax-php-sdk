# Integration

Third-party integration management

```php
$integrationApi = $client->getIntegrationApi();
```

## Class Name

`IntegrationApi`

## Methods

* [Get Integrations](../../doc/controllers/integration.md#get-integrations)
* [Get Integration](../../doc/controllers/integration.md#get-integration)
* [Put Verify Integration Token](../../doc/controllers/integration.md#put-verify-integration-token)
* [Delete Integration](../../doc/controllers/integration.md#delete-integration)
* [Post Integration Action](../../doc/controllers/integration.md#post-integration-action)


# Get Integrations

```php
function getIntegrations(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$integrationApi = $client->getIntegrationApi();
$apiResponse = $integrationApi->getIntegrations();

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


# Get Integration

```php
function getIntegration(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '41c344b6-bc2e-4092-a678-a1a8409a5c3d';

$integrationApi = $client->getIntegrationApi();
$apiResponse = $integrationApi->getIntegration($id);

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


# Put Verify Integration Token

```php
function putVerifyIntegrationToken(
    string $id,
    ?PutVerifyIntegrationTokenRequestBodyJson $body = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `body` | [`?PutVerifyIntegrationTokenRequestBodyJson`](../../doc/models/put-verify-integration-token-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '1d629d0a-761e-47be-9c95-b3b05359a005';

$body = PutVerifyIntegrationTokenRequestBodyJsonBuilder::init()
    ->token('string')
    ->build();

$integrationApi = $client->getIntegrationApi();
$apiResponse = $integrationApi->putVerifyIntegrationToken(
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


# Delete Integration

```php
function deleteIntegration(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'c5037cf1-72f1-43e3-8760-2b3d9eca01d9';

$integrationApi = $client->getIntegrationApi();
$apiResponse = $integrationApi->deleteIntegration($id);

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


# Post Integration Action

```php
function postIntegrationAction(string $id, string $action, ?array $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `action` | `string` | Template, Required | - |
| `body` | `?array` | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'fc3ca542-6b3b-41df-8926-c69ebb1332bb';

$action = 'string';

$integrationApi = $client->getIntegrationApi();
$apiResponse = $integrationApi->postIntegrationAction(
    $id,
    $action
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

