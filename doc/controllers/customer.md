# Customer

Customer management

```php
$customerApi = $client->getCustomerApi();
```

## Class Name

`CustomerApi`

## Methods

* [Get Customers](../../doc/controllers/customer.md#get-customers)
* [Post Customer](../../doc/controllers/customer.md#post-customer)
* [Delete Customer Bulk](../../doc/controllers/customer.md#delete-customer-bulk)
* [Put Restore Customer Bulk](../../doc/controllers/customer.md#put-restore-customer-bulk)
* [Post Find or Create Customer](../../doc/controllers/customer.md#post-find-or-create-customer)
* [Get Customer](../../doc/controllers/customer.md#get-customer)
* [Put Customer](../../doc/controllers/customer.md#put-customer)
* [Delete Customer](../../doc/controllers/customer.md#delete-customer)
* [Put Restore Customer](../../doc/controllers/customer.md#put-restore-customer)
* [Get Customer Files](../../doc/controllers/customer.md#get-customer-files)
* [Get Customer Payment Methods](../../doc/controllers/customer.md#get-customer-payment-methods)
* [Merge Customer](../../doc/controllers/customer.md#merge-customer)
* [Merge Duplicate Customers](../../doc/controllers/customer.md#merge-duplicate-customers)
* [Unmerge Customer](../../doc/controllers/customer.md#unmerge-customer)


# Get Customers

```php
function getCustomers(?int $page = null, ?int $perPage = null, ?string $keywords = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `?int` | Query, Optional | Page number for pagination |
| `perPage` | `?int` | Query, Optional | Number of items per page |
| `keywords` | `?string` | Query, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array`.

## Example Usage

```php
$page = 1;

$perPage = 10;

$keywords = 'string';

$customerApi = $client->getCustomerApi();
$apiResponse = $customerApi->getCustomers(
    $page,
    $perPage,
    $keywords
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


# Post Customer

```php
function postCustomer(array $body): ApiResponse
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

$customerApi = $client->getCustomerApi();
$apiResponse = $customerApi->postCustomer($body);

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


# Delete Customer Bulk

```php
function deleteCustomerBulk(?DeleteCustomerBulkRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`?DeleteCustomerBulkRequestBodyJson`](../../doc/models/delete-customer-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = DeleteCustomerBulkRequestBodyJsonBuilder::init()
    ->ids(
        [
            'f48f0a02-1cad-4651-8ae4-6c707231f0f3'
        ]
    )
    ->build();

$customerApi = $client->getCustomerApi();
$apiResponse = $customerApi->deleteCustomerBulk($body);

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


# Put Restore Customer Bulk

```php
function putRestoreCustomerBulk(?PutRestoreCustomerBulkRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`?PutRestoreCustomerBulkRequestBodyJson`](../../doc/models/put-restore-customer-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = PutRestoreCustomerBulkRequestBodyJsonBuilder::init()
    ->ids(
        [
            '162e114c-e700-4bf6-a82b-e896e9189445'
        ]
    )
    ->build();

$customerApi = $client->getCustomerApi();
$apiResponse = $customerApi->putRestoreCustomerBulk($body);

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


# Post Find or Create Customer

```php
function postFindOrCreateCustomer(array $body): ApiResponse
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

$customerApi = $client->getCustomerApi();
$apiResponse = $customerApi->postFindOrCreateCustomer($body);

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


# Get Customer

```php
function getCustomer(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array`.

## Example Usage

```php
$id = 'de697049-1950-40ea-993c-a20f21630e23';

$customerApi = $client->getCustomerApi();
$apiResponse = $customerApi->getCustomer($id);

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


# Put Customer

```php
function putCustomer(string $id, array $body): ApiResponse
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
$id = 'aafc5822-62f4-437a-9d61-ce48b0ea0bb4';

$body = ApiHelper::deserialize('{"key1":"val1","key2":"val2"}');

$customerApi = $client->getCustomerApi();
$apiResponse = $customerApi->putCustomer(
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


# Delete Customer

```php
function deleteCustomer(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '6b8eccd0-436a-4ccb-8f43-910bd91c71bf';

$customerApi = $client->getCustomerApi();
$apiResponse = $customerApi->deleteCustomer($id);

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


# Put Restore Customer

```php
function putRestoreCustomer(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'd03da812-92f2-4a62-ba2f-dc23cdada558';

$customerApi = $client->getCustomerApi();
$apiResponse = $customerApi->putRestoreCustomer($id);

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


# Get Customer Files

```php
function getCustomerFiles(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'c267a245-f412-48aa-b7e7-2245a9f5496e';

$customerApi = $client->getCustomerApi();
$apiResponse = $customerApi->getCustomerFiles($id);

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


# Get Customer Payment Methods

```php
function getCustomerPaymentMethods(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array[]`.

## Example Usage

```php
$id = '66a8212b-ce68-420d-a961-0f845c6a7607';

$customerApi = $client->getCustomerApi();
$apiResponse = $customerApi->getCustomerPaymentMethods($id);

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


# Merge Customer

```php
function mergeCustomer(string $id, ?MergeCustomerRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `body` | [`?MergeCustomerRequestBodyJson`](../../doc/models/merge-customer-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'baebe10b-4bac-4358-8ab1-c86f8e5a79fb';

$body = MergeCustomerRequestBodyJsonBuilder::init()
    ->duplicates(
        [
            '7d29292f-b705-4d68-91ef-f85dc49a187b'
        ]
    )
    ->build();

$customerApi = $client->getCustomerApi();
$apiResponse = $customerApi->mergeCustomer(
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


# Merge Duplicate Customers

```php
function mergeDuplicateCustomers(string $id, ?array $body = null): ApiResponse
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
$id = 'be5c8e68-449d-46ee-890e-138a4f77e22d';

$customerApi = $client->getCustomerApi();
$apiResponse = $customerApi->mergeDuplicateCustomers($id);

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


# Unmerge Customer

```php
function unmergeCustomer(string $id, string $mergeId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `mergeId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '385d5325-aadd-4a9f-b31b-2a90af8e5880';

$mergeId = 'bc0f1577-71e0-4199-8f94-2637605e3bf0';

$customerApi = $client->getCustomerApi();
$apiResponse = $customerApi->unmergeCustomer(
    $id,
    $mergeId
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

