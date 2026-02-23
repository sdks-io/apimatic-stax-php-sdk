# Merchant Admin

```php
$merchantAdminApi = $client->getMerchantAdminApi();
```

## Class Name

`MerchantAdminApi`

## Methods

* [Admin Get Merchants](../../doc/controllers/merchant-admin.md#admin-get-merchants)
* [Admin Post Merchant](../../doc/controllers/merchant-admin.md#admin-post-merchant)
* [Admin Get Merchant](../../doc/controllers/merchant-admin.md#admin-get-merchant)
* [Admin Put Merchant](../../doc/controllers/merchant-admin.md#admin-put-merchant)
* [Admin Delete Merchant](../../doc/controllers/merchant-admin.md#admin-delete-merchant)
* [Post Unassume Merchant](../../doc/controllers/merchant-admin.md#post-unassume-merchant)
* [Post Assume Merchant](../../doc/controllers/merchant-admin.md#post-assume-merchant)
* [Send Merchant Welcome](../../doc/controllers/merchant-admin.md#send-merchant-welcome)
* [Send Merchant ACH Rejection](../../doc/controllers/merchant-admin.md#send-merchant-ach-rejection)
* [Get Merchant Users](../../doc/controllers/merchant-admin.md#get-merchant-users)
* [Post Attach User](../../doc/controllers/merchant-admin.md#post-attach-user)
* [Put Attach User](../../doc/controllers/merchant-admin.md#put-attach-user)
* [Delete Unattach User](../../doc/controllers/merchant-admin.md#delete-unattach-user)
* [Admin Put User Merchant Option](../../doc/controllers/merchant-admin.md#admin-put-user-merchant-option)
* [Delete All Scheduled Invoices](../../doc/controllers/merchant-admin.md#delete-all-scheduled-invoices)


# Admin Get Merchants

```php
function adminGetMerchants(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$merchantAdminApi = $client->getMerchantAdminApi();
$apiResponse = $merchantAdminApi->adminGetMerchants();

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


# Admin Post Merchant

```php
function adminPostMerchant(array $body): ApiResponse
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

$merchantAdminApi = $client->getMerchantAdminApi();
$apiResponse = $merchantAdminApi->adminPostMerchant($body);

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


# Admin Get Merchant

```php
function adminGetMerchant(string $merchantId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$merchantId = '272ca3e7-f600-4565-866d-6d86abc3134b';

$merchantAdminApi = $client->getMerchantAdminApi();
$apiResponse = $merchantAdminApi->adminGetMerchant($merchantId);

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


# Admin Put Merchant

```php
function adminPutMerchant(string $merchantId, ?array $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Template, Required | - |
| `body` | `?array` | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$merchantId = 'd5bd3583-c466-4920-bc29-d9a79add866e';

$merchantAdminApi = $client->getMerchantAdminApi();
$apiResponse = $merchantAdminApi->adminPutMerchant($merchantId);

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


# Admin Delete Merchant

```php
function adminDeleteMerchant(string $merchantId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$merchantId = '8e0a07c0-8d1c-4983-bb5f-312d2a13e573';

$merchantAdminApi = $client->getMerchantAdminApi();
$apiResponse = $merchantAdminApi->adminDeleteMerchant($merchantId);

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


# Post Unassume Merchant

```php
function postUnassumeMerchant(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$merchantAdminApi = $client->getMerchantAdminApi();
$apiResponse = $merchantAdminApi->postUnassumeMerchant();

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


# Post Assume Merchant

```php
function postAssumeMerchant(string $merchantId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$merchantId = '0a2bbe76-d32e-45a4-ac7b-c3be73c5c48a';

$merchantAdminApi = $client->getMerchantAdminApi();
$apiResponse = $merchantAdminApi->postAssumeMerchant($merchantId);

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


# Send Merchant Welcome

```php
function sendMerchantWelcome(string $merchantId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$merchantId = 'e73074cc-d032-4741-866b-f74884d5bf83';

$merchantAdminApi = $client->getMerchantAdminApi();
$apiResponse = $merchantAdminApi->sendMerchantWelcome($merchantId);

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


# Send Merchant ACH Rejection

```php
function sendMerchantAchRejection(string $merchantId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$merchantId = 'eb8ed02e-8702-4a41-b49a-e8e2e12292f6';

$merchantAdminApi = $client->getMerchantAdminApi();
$apiResponse = $merchantAdminApi->sendMerchantAchRejection($merchantId);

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


# Get Merchant Users

```php
function getMerchantUsers(string $merchantId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$merchantId = '330f952b-52d1-428a-bab9-80327fdaa913';

$merchantAdminApi = $client->getMerchantAdminApi();
$apiResponse = $merchantAdminApi->getMerchantUsers($merchantId);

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


# Post Attach User

```php
function postAttachUser(string $merchantId, string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Template, Required | - |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$merchantId = 'd0ef00bb-77de-459a-9138-e5755e06e39b';

$id = '5a240a2d-ed9b-443a-ab39-8666de63e8b9';

$merchantAdminApi = $client->getMerchantAdminApi();
$apiResponse = $merchantAdminApi->postAttachUser(
    $merchantId,
    $id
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


# Put Attach User

```php
function putAttachUser(string $merchantId, string $id, ?array $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Template, Required | - |
| `id` | `string` | Template, Required | - |
| `body` | `?array` | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$merchantId = 'ae192046-cdca-4dc8-8af9-9da2031a4057';

$id = '1901ef23-b035-43ec-bb7c-a5db17827257';

$merchantAdminApi = $client->getMerchantAdminApi();
$apiResponse = $merchantAdminApi->putAttachUser(
    $merchantId,
    $id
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


# Delete Unattach User

```php
function deleteUnattachUser(string $merchantId, string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Template, Required | - |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$merchantId = '8d206040-53d4-4e2c-b5cd-439b445b8500';

$id = '32f93731-3052-4771-abc0-a087b7f4bfce';

$merchantAdminApi = $client->getMerchantAdminApi();
$apiResponse = $merchantAdminApi->deleteUnattachUser(
    $merchantId,
    $id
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


# Admin Put User Merchant Option

```php
function adminPutUserMerchantOption(string $merchantId, string $id, string $option): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Template, Required | - |
| `id` | `string` | Template, Required | - |
| `option` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$merchantId = '1781409f-287d-45d9-af5d-08708d0da58a';

$id = 'bc260bdc-3e15-4c3d-abbd-bdba7df8dc6b';

$option = 'string';

$merchantAdminApi = $client->getMerchantAdminApi();
$apiResponse = $merchantAdminApi->adminPutUserMerchantOption(
    $merchantId,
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


# Delete All Scheduled Invoices

```php
function deleteAllScheduledInvoices(string $merchantId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$merchantId = '8e0a07c0-8d1c-4983-bb5f-312d2a13e573';

$merchantAdminApi = $client->getMerchantAdminApi();
$apiResponse = $merchantAdminApi->deleteAllScheduledInvoices($merchantId);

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

