# FlowHunt\AmICitedRankingsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getRankingsMeta()**](AmICitedRankingsApi.md#getRankingsMeta) | **GET** /v2/public/amicited/rankings/meta | Get Rankings Meta |
| [**getRankingsReport()**](AmICitedRankingsApi.md#getRankingsReport) | **GET** /v2/public/amicited/rankings/{week}/{report}/{engine}/{category}/{intent}/{period} | Get Rankings Report |


## `getRankingsMeta()`

```php
getRankingsMeta(): \FlowHunt\Model\RankingsMetaResponse
```

Get Rankings Meta

The catalogue, the published weeks and every publication threshold.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedRankingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->getRankingsMeta();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedRankingsApi->getRankingsMeta: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\FlowHunt\Model\RankingsMetaResponse**](../Model/RankingsMetaResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getRankingsReport()`

```php
getRankingsReport($week, $report, $engine, $category, $intent, $period): \FlowHunt\Model\RankingsReportResponse
```

Get Rankings Report

One report for one split and period of a published week.  ``week`` is ``latest`` or an ISO week such as ``2026-W42``; ``all`` stands for \"not split\" in the engine, category and intent segments.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedRankingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$week = 'week_example'; // string
$report = 'report_example'; // string
$engine = 'engine_example'; // string
$category = 'category_example'; // string
$intent = 'intent_example'; // string
$period = 'period_example'; // string

try {
    $result = $apiInstance->getRankingsReport($week, $report, $engine, $category, $intent, $period);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedRankingsApi->getRankingsReport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **week** | **string**|  | |
| **report** | **string**|  | |
| **engine** | **string**|  | |
| **category** | **string**|  | |
| **intent** | **string**|  | |
| **period** | **string**|  | |

### Return type

[**\FlowHunt\Model\RankingsReportResponse**](../Model/RankingsReportResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
