# Team Registration

```php
$teamRegistrationApi = $client->getTeamRegistrationApi();
```

## Class Name

`TeamRegistrationApi`

## Methods

* [Get Team Registration](../../doc/controllers/team-registration.md#get-team-registration)
* [Put Team Registration](../../doc/controllers/team-registration.md#put-team-registration)
* [Put Registration Sign](../../doc/controllers/team-registration.md#put-registration-sign)
* [Put Auto Verification Accept](../../doc/controllers/team-registration.md#put-auto-verification-accept)
* [Post Team Registration File](../../doc/controllers/team-registration.md#post-team-registration-file)
* [Put Team Registration File](../../doc/controllers/team-registration.md#put-team-registration-file)
* [Delete Team Registration File](../../doc/controllers/team-registration.md#delete-team-registration-file)
* [Get Registration for Merchant](../../doc/controllers/team-registration.md#get-registration-for-merchant)


# Get Team Registration

```php
function getTeamRegistration(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array`.

## Example Usage

```php
$teamRegistrationApi = $client->getTeamRegistrationApi();
$apiResponse = $teamRegistrationApi->getTeamRegistration();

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


# Put Team Registration

```php
function putTeamRegistration(array $body): ApiResponse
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

$teamRegistrationApi = $client->getTeamRegistrationApi();
$apiResponse = $teamRegistrationApi->putTeamRegistration($body);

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


# Put Registration Sign

```php
function putRegistrationSign(?PutRegistrationSignRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`?PutRegistrationSignRequestBodyJson`](../../doc/models/put-registration-sign-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = PutRegistrationSignRequestBodyJsonBuilder::init()
    ->signature('string')
    ->build();

$teamRegistrationApi = $client->getTeamRegistrationApi();
$apiResponse = $teamRegistrationApi->putRegistrationSign($body);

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


# Put Auto Verification Accept

```php
function putAutoVerificationAccept(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$teamRegistrationApi = $client->getTeamRegistrationApi();
$apiResponse = $teamRegistrationApi->putAutoVerificationAccept();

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


# Post Team Registration File

```php
function postTeamRegistrationFile(?FileWrapper $file = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `file` | `?FileWrapper` | Form, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$teamRegistrationApi = $client->getTeamRegistrationApi();
$apiResponse = $teamRegistrationApi->postTeamRegistrationFile();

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


# Put Team Registration File

```php
function putTeamRegistrationFile(string $fileId, ?FileWrapper $file = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fileId` | `string` | Template, Required | - |
| `file` | `?FileWrapper` | Form, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$fileId = 'acbfefb7-8abe-40bf-9281-4178ba272f47';

$teamRegistrationApi = $client->getTeamRegistrationApi();
$apiResponse = $teamRegistrationApi->putTeamRegistrationFile($fileId);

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


# Delete Team Registration File

```php
function deleteTeamRegistrationFile(string $fileId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fileId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$fileId = '8164b35b-f2db-4a38-962f-90f4b1bdc6a3';

$teamRegistrationApi = $client->getTeamRegistrationApi();
$apiResponse = $teamRegistrationApi->deleteTeamRegistrationFile($fileId);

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


# Get Registration for Merchant

```php
function getRegistrationForMerchant(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '6fd1b462-554c-4fc0-8f18-334df92cdaca';

$teamRegistrationApi = $client->getTeamRegistrationApi();
$apiResponse = $teamRegistrationApi->getRegistrationForMerchant($id);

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

