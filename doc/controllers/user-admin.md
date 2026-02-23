# User Admin

```php
$userAdminApi = $client->getUserAdminApi();
```

## Class Name

`UserAdminApi`

## Methods

* [Admin Get Users](../../doc/controllers/user-admin.md#admin-get-users)
* [Admin Post User](../../doc/controllers/user-admin.md#admin-post-user)
* [Admin Get User](../../doc/controllers/user-admin.md#admin-get-user)
* [Admin Put User](../../doc/controllers/user-admin.md#admin-put-user)
* [Admin Delete User](../../doc/controllers/user-admin.md#admin-delete-user)
* [Admin Put Resend Verification](../../doc/controllers/user-admin.md#admin-put-resend-verification)
* [Admin Restore User](../../doc/controllers/user-admin.md#admin-restore-user)
* [Admin Get Weekly Summaries](../../doc/controllers/user-admin.md#admin-get-weekly-summaries)


# Admin Get Users

```php
function adminGetUsers(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$userAdminApi = $client->getUserAdminApi();
$apiResponse = $userAdminApi->adminGetUsers();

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


# Admin Post User

```php
function adminPostUser(array $body): ApiResponse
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

$userAdminApi = $client->getUserAdminApi();
$apiResponse = $userAdminApi->adminPostUser($body);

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


# Admin Get User

```php
function adminGetUser(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '19037bb1-2d76-4602-8296-4c8e617e6d08';

$userAdminApi = $client->getUserAdminApi();
$apiResponse = $userAdminApi->adminGetUser($id);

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


# Admin Put User

```php
function adminPutUser(string $id, ?array $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `body` | `?array` | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '5eab8ad9-01f2-43a9-94a5-fa1f2f654acd';

$userAdminApi = $client->getUserAdminApi();
$apiResponse = $userAdminApi->adminPutUser($id);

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


# Admin Delete User

```php
function adminDeleteUser(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '8ea20e7d-3c45-4edb-8207-c52aace36cad';

$userAdminApi = $client->getUserAdminApi();
$apiResponse = $userAdminApi->adminDeleteUser($id);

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


# Admin Put Resend Verification

```php
function adminPutResendVerification(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '64d753e3-8971-4fb8-83fd-22d2ade37377';

$userAdminApi = $client->getUserAdminApi();
$apiResponse = $userAdminApi->adminPutResendVerification($id);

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


# Admin Restore User

```php
function adminRestoreUser(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'd731918f-8f1f-4b2e-bc4e-602166dac094';

$userAdminApi = $client->getUserAdminApi();
$apiResponse = $userAdminApi->adminRestoreUser($id);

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


# Admin Get Weekly Summaries

```php
function adminGetWeeklySummaries(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '8fe67a3e-a425-462c-b6e5-5407166abdae';

$userAdminApi = $client->getUserAdminApi();
$apiResponse = $userAdminApi->adminGetWeeklySummaries($id);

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

