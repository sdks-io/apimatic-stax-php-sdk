# Team Funding Accounts

```php
$teamFundingAccountsApi = $client->getTeamFundingAccountsApi();
```

## Class Name

`TeamFundingAccountsApi`

## Methods

* [Get Team Funding Accounts](../../doc/controllers/team-funding-accounts.md#get-team-funding-accounts)
* [Create Team Funding Account](../../doc/controllers/team-funding-accounts.md#create-team-funding-account)
* [Get Team Funding Account](../../doc/controllers/team-funding-accounts.md#get-team-funding-account)
* [Update Team Funding Account](../../doc/controllers/team-funding-accounts.md#update-team-funding-account)
* [Delete Team Funding Account](../../doc/controllers/team-funding-accounts.md#delete-team-funding-account)
* [Post Team Funding Account File](../../doc/controllers/team-funding-accounts.md#post-team-funding-account-file)
* [Delete Team Funding Account File](../../doc/controllers/team-funding-accounts.md#delete-team-funding-account-file)
* [Get Team Funding Account Files](../../doc/controllers/team-funding-accounts.md#get-team-funding-account-files)


# Get Team Funding Accounts

```php
function getTeamFundingAccounts(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array[]`.

## Example Usage

```php
$teamFundingAccountsApi = $client->getTeamFundingAccountsApi();
$apiResponse = $teamFundingAccountsApi->getTeamFundingAccounts();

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


# Create Team Funding Account

```php
function createTeamFundingAccount(array $body): ApiResponse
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

$teamFundingAccountsApi = $client->getTeamFundingAccountsApi();
$apiResponse = $teamFundingAccountsApi->createTeamFundingAccount($body);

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


# Get Team Funding Account

```php
function getTeamFundingAccount(string $accountId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$accountId = 'c154d109-b3d2-42b1-bede-f4f799ff5aba';

$teamFundingAccountsApi = $client->getTeamFundingAccountsApi();
$apiResponse = $teamFundingAccountsApi->getTeamFundingAccount($accountId);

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


# Update Team Funding Account

```php
function updateTeamFundingAccount(string $accountId, array $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `string` | Template, Required | - |
| `body` | `array` | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$accountId = '461ba183-9c75-4c18-afe7-1e056f8b0c51';

$body = ApiHelper::deserialize('{"key1":"val1","key2":"val2"}');

$teamFundingAccountsApi = $client->getTeamFundingAccountsApi();
$apiResponse = $teamFundingAccountsApi->updateTeamFundingAccount(
    $accountId,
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


# Delete Team Funding Account

```php
function deleteTeamFundingAccount(string $accountId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$accountId = '9ec20974-2e06-4a10-a450-48d7beba69c5';

$teamFundingAccountsApi = $client->getTeamFundingAccountsApi();
$apiResponse = $teamFundingAccountsApi->deleteTeamFundingAccount($accountId);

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


# Post Team Funding Account File

```php
function postTeamFundingAccountFile(string $accountId, ?FileWrapper $file = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `string` | Template, Required | - |
| `file` | `?FileWrapper` | Form, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$accountId = '97278b3b-aae5-4030-9b48-dae874ed92ec';

$teamFundingAccountsApi = $client->getTeamFundingAccountsApi();
$apiResponse = $teamFundingAccountsApi->postTeamFundingAccountFile($accountId);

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


# Delete Team Funding Account File

```php
function deleteTeamFundingAccountFile(string $accountId, string $fileId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `string` | Template, Required | - |
| `fileId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$accountId = '1601cfa4-894c-4e97-b5a0-df16d59393a8';

$fileId = 'af2008a7-9a87-4494-a096-cd4eab14079b';

$teamFundingAccountsApi = $client->getTeamFundingAccountsApi();
$apiResponse = $teamFundingAccountsApi->deleteTeamFundingAccountFile(
    $accountId,
    $fileId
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


# Get Team Funding Account Files

```php
function getTeamFundingAccountFiles(string $accountId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$accountId = '48a386e9-192c-4b04-a3b2-0cd43650d865';

$teamFundingAccountsApi = $client->getTeamFundingAccountsApi();
$apiResponse = $teamFundingAccountsApi->getTeamFundingAccountFiles($accountId);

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

