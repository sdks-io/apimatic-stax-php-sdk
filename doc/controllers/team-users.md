# Team Users

```php
$teamUsersApi = $client->getTeamUsersApi();
```

## Class Name

`TeamUsersApi`

## Methods

* [Get Team Users](../../doc/controllers/team-users.md#get-team-users)
* [Post Team User](../../doc/controllers/team-users.md#post-team-user)
* [Get Team User Ids](../../doc/controllers/team-users.md#get-team-user-ids)
* [Get Team User](../../doc/controllers/team-users.md#get-team-user)
* [Put Team User](../../doc/controllers/team-users.md#put-team-user)
* [Put User Merchant Option](../../doc/controllers/team-users.md#put-user-merchant-option)


# Get Team Users

```php
function getTeamUsers(?int $page = null, ?int $perPage = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `?int` | Query, Optional | Page number for pagination |
| `perPage` | `?int` | Query, Optional | Number of items per page |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array`.

## Example Usage

```php
$page = 1;

$perPage = 10;

$teamUsersApi = $client->getTeamUsersApi();
$apiResponse = $teamUsersApi->getTeamUsers(
    $page,
    $perPage
);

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


# Post Team User

```php
function postTeamUser(array $body): ApiResponse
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

$teamUsersApi = $client->getTeamUsersApi();
$apiResponse = $teamUsersApi->postTeamUser($body);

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


# Get Team User Ids

```php
function getTeamUserIds(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `string[]`.

## Example Usage

```php
$teamUsersApi = $client->getTeamUsersApi();
$apiResponse = $teamUsersApi->getTeamUserIds();

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'string[]:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response

```
[
  "98a9d57d-b25d-47f7-9ee0-e94af9b29955"
]
```


# Get Team User

```php
function getTeamUser(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array`.

## Example Usage

```php
$id = '62f95e70-66c6-461f-9f5b-bc25a310264d';

$teamUsersApi = $client->getTeamUsersApi();
$apiResponse = $teamUsersApi->getTeamUser($id);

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


# Put Team User

```php
function putTeamUser(string $id, array $body): ApiResponse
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
$id = 'b4dd56cd-e3c9-4455-a03d-811da71cf380';

$body = ApiHelper::deserialize('{"key1":"val1","key2":"val2"}');

$teamUsersApi = $client->getTeamUsersApi();
$apiResponse = $teamUsersApi->putTeamUser(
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


# Put User Merchant Option

```php
function putUserMerchantOption(string $id, string $option, ?array $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `option` | `string` | Template, Required | - |
| `body` | `?array` | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'fdadc07a-2012-47ba-a979-74312d647c26';

$option = 'string';

$teamUsersApi = $client->getTeamUsersApi();
$apiResponse = $teamUsersApi->putUserMerchantOption(
    $id,
    $option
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

