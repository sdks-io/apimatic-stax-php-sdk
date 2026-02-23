# Invoice

Invoice management

```php
$invoiceApi = $client->getInvoiceApi();
```

## Class Name

`InvoiceApi`

## Methods

* [Get Invoices](../../doc/controllers/invoice.md#get-invoices)
* [Post Invoice](../../doc/controllers/invoice.md#post-invoice)
* [Get Invoice](../../doc/controllers/invoice.md#get-invoice)
* [Put Invoice](../../doc/controllers/invoice.md#put-invoice)
* [Delete Invoice](../../doc/controllers/invoice.md#delete-invoice)
* [Put Send Invoice](../../doc/controllers/invoice.md#put-send-invoice)
* [Put Send Invoice Bulk](../../doc/controllers/invoice.md#put-send-invoice-bulk)
* [Put Test Attachment](../../doc/controllers/invoice.md#put-test-attachment)
* [Post Send Later](../../doc/controllers/invoice.md#post-send-later)
* [Post Invoice Payment](../../doc/controllers/invoice.md#post-invoice-payment)
* [Post Invoice Manual Payment](../../doc/controllers/invoice.md#post-invoice-manual-payment)


# Get Invoices

```php
function getInvoices(?int $page = null, ?int $perPage = null): ApiResponse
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

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->getInvoices(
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


# Post Invoice

```php
function postInvoice(array $body): ApiResponse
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

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->postInvoice($body);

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


# Get Invoice

```php
function getInvoice(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array`.

## Example Usage

```php
$id = '81151595-7c10-4299-be43-7704793ef793';

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->getInvoice($id);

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


# Put Invoice

```php
function putInvoice(string $id, array $body): ApiResponse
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
$id = 'c9a88204-db77-49b2-8c2c-f889023c6f8d';

$body = ApiHelper::deserialize('{"key1":"val1","key2":"val2"}');

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->putInvoice(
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


# Delete Invoice

```php
function deleteInvoice(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '40e95c07-2473-4600-ad82-f3b3b8cd53a7';

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->deleteInvoice($id);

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


# Put Send Invoice

```php
function putSendInvoice(string $id, string $method): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `method` | [`string(PutSendInvoiceMethod)`](../../doc/models/put-send-invoice-method.md) | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '3986a8a3-de88-4639-a4df-b23909a8328e';

$method = PutSendInvoiceMethod::EMAIL;

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->putSendInvoice(
    $id,
    $method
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


# Put Send Invoice Bulk

```php
function putSendInvoiceBulk(string $method, ?PutSendInvoiceBulkRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`string(PutSendInvoiceBulkMethod)`](../../doc/models/put-send-invoice-bulk-method.md) | Template, Required | - |
| `body` | [`?PutSendInvoiceBulkRequestBodyJson`](../../doc/models/put-send-invoice-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$method = PutSendInvoiceBulkMethod::EMAIL;

$body = PutSendInvoiceBulkRequestBodyJsonBuilder::init()
    ->invoiceIds(
        [
            'b2306869-442a-421c-8b1e-87e1077724fe'
        ]
    )
    ->build();

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->putSendInvoiceBulk(
    $method,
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


# Put Test Attachment

```php
function putTestAttachment(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '40b10596-acc0-4112-a792-6ee66a974760';

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->putTestAttachment($id);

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


# Post Send Later

```php
function postSendLater(string $id, string $method, ?PostSendLaterRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `method` | [`string(PostSendLaterMethod)`](../../doc/models/post-send-later-method.md) | Template, Required | - |
| `body` | [`?PostSendLaterRequestBodyJson`](../../doc/models/post-send-later-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '8c4fc874-5b49-48f1-b281-9a32d6c6fe1f';

$method = PostSendLaterMethod::EMAIL;

$body = PostSendLaterRequestBodyJsonBuilder::init()
    ->sendAt(DateTimeHelper::fromRfc3339DateTime('2026-02-19T11:30:08.0367268Z'))
    ->build();

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->postSendLater(
    $id,
    $method,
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


# Post Invoice Payment

```php
function postInvoicePayment(string $id, PostInvoicePaymentRequestBodyJson $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `body` | [`PostInvoicePaymentRequestBodyJson`](../../doc/models/post-invoice-payment-request-body-json.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'd2bd0f69-cfbc-46b4-b6ca-7437a6b397aa';

$body = PostInvoicePaymentRequestBodyJsonBuilder::init()
    ->paymentMethodId('00aa237f-4511-4727-b657-6f13f8497a82')
    ->applyBalance(true)
    ->build();

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->postInvoicePayment(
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


# Post Invoice Manual Payment

```php
function postInvoiceManualPayment(
    string $id,
    string $method,
    ?PostInvoiceManualPaymentRequestBodyJson $body = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `method` | [`string(PostInvoiceManualPaymentMethod)`](../../doc/models/post-invoice-manual-payment-method.md) | Template, Required | - |
| `body` | [`?PostInvoiceManualPaymentRequestBodyJson`](../../doc/models/post-invoice-manual-payment-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '2ece5d32-0d05-473b-b017-8ab6354a7515';

$method = PostInvoiceManualPaymentMethod::CASH;

$body = PostInvoiceManualPaymentRequestBodyJsonBuilder::init()
    ->total(50)
    ->build();

$invoiceApi = $client->getInvoiceApi();
$apiResponse = $invoiceApi->postInvoiceManualPayment(
    $id,
    $method,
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

