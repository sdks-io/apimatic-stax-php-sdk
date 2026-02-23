# Reporting

Reporting and summaries

```php
$reportingApi = $client->getReportingApi();
```

## Class Name

`ReportingApi`

## Methods

* [Get Report](../../doc/controllers/reporting.md#get-report)
* [Get Team Summary](../../doc/controllers/reporting.md#get-team-summary)


# Get Report

```php
function getReport(?\DateTime $startDate = null, ?\DateTime $endDate = null): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `startDate` | `?DateTime` | Query, Optional | - |
| `endDate` | `?DateTime` | Query, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$startDate = DateTimeHelper::fromSimpleDate('2026-02-19');

$endDate = DateTimeHelper::fromSimpleDate('2026-02-19');

$reportingApi = $client->getReportingApi();
$apiResponse = $reportingApi->getReport(
    $startDate,
    $endDate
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


# Get Team Summary

```php
function getTeamSummary(): ApiResponse
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$reportingApi = $client->getReportingApi();
$apiResponse = $reportingApi->getTeamSummary();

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

