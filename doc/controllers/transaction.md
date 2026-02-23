# Transaction

Transaction processing and management

```php
$transactionApi = $client->getTransactionApi();
```

## Class Name

`TransactionApi`

## Methods

* [Get Transactions](../../doc/controllers/transaction.md#get-transactions)
* [Post Transaction](../../doc/controllers/transaction.md#post-transaction)
* [Get Transaction](../../doc/controllers/transaction.md#get-transaction)
* [Put Transaction](../../doc/controllers/transaction.md#put-transaction)
* [Post Refund](../../doc/controllers/transaction.md#post-refund)
* [Post Void](../../doc/controllers/transaction.md#post-void)
* [Post Void or Refund](../../doc/controllers/transaction.md#post-void-or-refund)
* [Post Capture](../../doc/controllers/transaction.md#post-capture)
* [Get Related Transaction](../../doc/controllers/transaction.md#get-related-transaction)
* [Put Receipt](../../doc/controllers/transaction.md#put-receipt)
* [Post Receipt](../../doc/controllers/transaction.md#post-receipt)
* [Put Email Receipt](../../doc/controllers/transaction.md#put-email-receipt)
* [Post Email Receipt](../../doc/controllers/transaction.md#post-email-receipt)
* [Put Sms Receipt](../../doc/controllers/transaction.md#put-sms-receipt)
* [Post Sms Receipt](../../doc/controllers/transaction.md#post-sms-receipt)
* [Put Receipt Bulk Method](../../doc/controllers/transaction.md#put-receipt-bulk-method)
* [Put Receipt Bulk](../../doc/controllers/transaction.md#put-receipt-bulk)
* [Post Transaction Log](../../doc/controllers/transaction.md#post-transaction-log)
* [Get Transaction Funding](../../doc/controllers/transaction.md#get-transaction-funding)


# Get Transactions

```php
function getTransactions(
    ?int $page = null,
    ?int $perPage = null,
    ?string $keywords = null,
    ?\DateTime $startDate = null,
    ?\DateTime $endDate = null,
    ?string $type = null,
    ?bool $success = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `?int` | Query, Optional | Page number for pagination |
| `perPage` | `?int` | Query, Optional | Number of items per page |
| `keywords` | `?string` | Query, Optional | - |
| `startDate` | `?DateTime` | Query, Optional | - |
| `endDate` | `?DateTime` | Query, Optional | - |
| `type` | `?string` | Query, Optional | - |
| `success` | `?bool` | Query, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array`.

## Example Usage

```php
$page = 1;

$perPage = 10;

$keywords = 'string';

$startDate = DateTimeHelper::fromSimpleDate('2026-02-19');

$endDate = DateTimeHelper::fromSimpleDate('2026-02-19');

$type = 'string';

$success = true;

$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->getTransactions(
    $page,
    $perPage,
    $keywords,
    $startDate,
    $endDate,
    $type,
    $success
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


# Post Transaction

```php
function postTransaction(array $body): ApiResponse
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

$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->postTransaction($body);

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


# Get Transaction

```php
function getTransaction(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array`.

## Example Usage

```php
$id = '9e5a6f9d-ae83-4f4b-b89e-e376a3b7d966';

$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->getTransaction($id);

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


# Put Transaction

```php
function putTransaction(string $id, ?PutTransactionRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `body` | [`?PutTransactionRequestBodyJson`](../../doc/models/put-transaction-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'b7dc6b43-45f8-4075-a4f0-5f53a7673526';

$body = PutTransactionRequestBodyJsonBuilder::init()
    ->meta(ApiHelper::deserialize('{}'))
    ->build();

$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->putTransaction(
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


# Post Refund

```php
function postRefund(string $id, ?PostRefundRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `body` | [`?PostRefundRequestBodyJson`](../../doc/models/post-refund-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array`.

## Example Usage

```php
$id = 'd5be49c9-1035-4718-8ea9-ae8642f12638';

$body = PostRefundRequestBodyJsonBuilder::init()
    ->total(50)
    ->build();

$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->postRefund(
    $id,
    $body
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


# Post Void

```php
function postVoid(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `array`.

## Example Usage

```php
$id = 'fb65aad6-0d2e-4f5e-b269-3eddc2fc7065';

$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->postVoid($id);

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


# Post Void or Refund

```php
function postVoidOrRefund(string $id, ?PostVoidOrRefundRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `body` | [`?PostVoidOrRefundRequestBodyJson`](../../doc/models/post-void-or-refund-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '3e9afa46-6e98-4ceb-afee-b5d5ceb66c02';

$body = PostVoidOrRefundRequestBodyJsonBuilder::init()
    ->total(50)
    ->build();

$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->postVoidOrRefund(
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


# Post Capture

```php
function postCapture(string $id, ?PostCaptureRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `body` | [`?PostCaptureRequestBodyJson`](../../doc/models/post-capture-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '106a3f6a-91e5-4f04-bb62-62b545983b93';

$body = PostCaptureRequestBodyJsonBuilder::init()
    ->total(50)
    ->build();

$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->postCapture(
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


# Get Related Transaction

```php
function getRelatedTransaction(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'c00ffecd-a725-445a-aa69-22ae42567f00';

$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->getRelatedTransaction($id);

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


# Put Receipt

```php
function putReceipt(string $id, string $method, ?PutReceiptRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `method` | [`string(PutReceiptMethod)`](../../doc/models/put-receipt-method.md) | Template, Required | - |
| `body` | [`?PutReceiptRequestBodyJson`](../../doc/models/put-receipt-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'a5dfe5e0-325f-4ada-8f3f-0e43d8008bb5';

$method = PutReceiptMethod::EMAIL;

$body = PutReceiptRequestBodyJsonBuilder::init()
    ->email('user@example.com')
    ->phone('string')
    ->build();

$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->putReceipt(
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


# Post Receipt

```php
function postReceipt(string $id, string $method, ?array $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `method` | [`string(PostReceiptMethod)`](../../doc/models/post-receipt-method.md) | Template, Required | - |
| `body` | `?array` | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '23a84d63-5733-4e9e-b078-1a3e15c155f0';

$method = PostReceiptMethod::EMAIL;

$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->postReceipt(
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


# Put Email Receipt

```php
function putEmailReceipt(string $id, ?PutEmailReceiptRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `body` | [`?PutEmailReceiptRequestBodyJson`](../../doc/models/put-email-receipt-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '0c573f40-814a-49c1-973a-0998b4d49fdd';

$body = PutEmailReceiptRequestBodyJsonBuilder::init()
    ->email('user@example.com')
    ->build();

$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->putEmailReceipt(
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


# Post Email Receipt

```php
function postEmailReceipt(string $id, ?PostEmailReceiptRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `body` | [`?PostEmailReceiptRequestBodyJson`](../../doc/models/post-email-receipt-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'ea1ecfc6-2cc5-41c2-a7e4-885d894aa241';

$body = PostEmailReceiptRequestBodyJsonBuilder::init()
    ->email('user@example.com')
    ->build();

$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->postEmailReceipt(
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


# Put Sms Receipt

```php
function putSmsReceipt(string $id, ?PutSmsReceiptRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `body` | [`?PutSmsReceiptRequestBodyJson`](../../doc/models/put-sms-receipt-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = 'b0e7e7cd-c3bc-468e-a52d-553205fe6266';

$body = PutSmsReceiptRequestBodyJsonBuilder::init()
    ->phone('string')
    ->build();

$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->putSmsReceipt(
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


# Post Sms Receipt

```php
function postSmsReceipt(string $id, ?PostSmsReceiptRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `body` | [`?PostSmsReceiptRequestBodyJson`](../../doc/models/post-sms-receipt-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '11694b8e-b5d5-473c-b91d-914f5806bf49';

$body = PostSmsReceiptRequestBodyJsonBuilder::init()
    ->phone('string')
    ->build();

$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->postSmsReceipt(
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


# Put Receipt Bulk Method

```php
function putReceiptBulkMethod(string $method, ?PutReceiptBulkMethodRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`string(PutReceiptBulkMethodMethod)`](../../doc/models/put-receipt-bulk-method-method.md) | Template, Required | - |
| `body` | [`?PutReceiptBulkMethodRequestBodyJson`](../../doc/models/put-receipt-bulk-method-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$method = PutReceiptBulkMethodMethod::EMAIL;

$body = PutReceiptBulkMethodRequestBodyJsonBuilder::init()
    ->transactionIds(
        [
            'c29dcf19-ff14-4e95-840e-aa9ff5c44854'
        ]
    )
    ->build();

$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->putReceiptBulkMethod(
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


# Put Receipt Bulk

```php
function putReceiptBulk(?PutReceiptBulkRequestBodyJson $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`?PutReceiptBulkRequestBodyJson`](../../doc/models/put-receipt-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = PutReceiptBulkRequestBodyJsonBuilder::init()
    ->transactionIds(
        [
            'f1dc205a-b708-421b-8fb7-db227a386486'
        ]
    )
    ->build();

$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->putReceiptBulk($body);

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


# Post Transaction Log

```php
function postTransactionLog(?array $body = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `?array` | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->postTransactionLog();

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


# Get Transaction Funding

```php
function getTransactionFunding(string $id): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$id = '97a483e2-c46f-44a6-8049-000ef8da33ee';

$transactionApi = $client->getTransactionApi();
$apiResponse = $transactionApi->getTransactionFunding($id);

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

