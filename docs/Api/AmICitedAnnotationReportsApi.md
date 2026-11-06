# FlowHunt\AmICitedAnnotationReportsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAnnotationReportLedger()**](AmICitedAnnotationReportsApi.md#getAnnotationReportLedger) | **GET** /v2/amicited/annotation-reports/ledger | Get Annotation Report Ledger |
| [**getAnnotationReportRollups()**](AmICitedAnnotationReportsApi.md#getAnnotationReportRollups) | **GET** /v2/amicited/annotation-reports/rollups | Get Annotation Report Rollups |
| [**getAnnotationReportSummary()**](AmICitedAnnotationReportsApi.md#getAnnotationReportSummary) | **GET** /v2/amicited/annotation-reports/summary | Get Annotation Report Summary |


## `getAnnotationReportLedger()`

```php
getAnnotationReportLedger($workspace_id, $domain_id, $event_from, $event_to, $evaluate_from, $evaluate_to, $dimension, $bucket, $page, $page_size): \FlowHunt\Model\AnnotationReportLedgerResponse
```

Get Annotation Report Ledger

Return one active-annotation ledger page with persisted evaluator evidence.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: APIKeyHeader
$config = FlowHunt\Configuration::getDefaultConfiguration()->setApiKey('Api-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = FlowHunt\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Api-Key', 'Bearer');

// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\AmICitedAnnotationReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$event_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Annotation event date from
$event_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Annotation event date through
$evaluate_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Checkpoint date from
$evaluate_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Checkpoint date through
$dimension = 'dimension_example'; // string | Roll-up drill-down dimension
$bucket = 'bucket_example'; // string | Roll-up drill-down bucket key
$page = 1; // int
$page_size = 50; // int

try {
    $result = $apiInstance->getAnnotationReportLedger($workspace_id, $domain_id, $event_from, $event_to, $evaluate_from, $evaluate_to, $dimension, $bucket, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnnotationReportsApi->getAnnotationReportLedger: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **event_from** | **\DateTime**| Annotation event date from | [optional] |
| **event_to** | **\DateTime**| Annotation event date through | [optional] |
| **evaluate_from** | **\DateTime**| Checkpoint date from | [optional] |
| **evaluate_to** | **\DateTime**| Checkpoint date through | [optional] |
| **dimension** | **string**| Roll-up drill-down dimension | [optional] |
| **bucket** | **string**| Roll-up drill-down bucket key | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **page_size** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AnnotationReportLedgerResponse**](../Model/AnnotationReportLedgerResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAnnotationReportRollups()`

```php
getAnnotationReportRollups($dimension, $workspace_id, $domain_id, $event_from, $event_to, $evaluate_from, $evaluate_to): \FlowHunt\Model\AnnotationReportRollupsResponse
```

Get Annotation Report Rollups

Return historical outcome counts grouped by the requested dimension.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: APIKeyHeader
$config = FlowHunt\Configuration::getDefaultConfiguration()->setApiKey('Api-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = FlowHunt\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Api-Key', 'Bearer');

// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\AmICitedAnnotationReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$dimension = 'dimension_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$event_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Annotation event date from
$event_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Annotation event date through
$evaluate_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Checkpoint date from
$evaluate_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Checkpoint date through

try {
    $result = $apiInstance->getAnnotationReportRollups($dimension, $workspace_id, $domain_id, $event_from, $event_to, $evaluate_from, $evaluate_to);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnnotationReportsApi->getAnnotationReportRollups: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **dimension** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **event_from** | **\DateTime**| Annotation event date from | [optional] |
| **event_to** | **\DateTime**| Annotation event date through | [optional] |
| **evaluate_from** | **\DateTime**| Checkpoint date from | [optional] |
| **evaluate_to** | **\DateTime**| Checkpoint date through | [optional] |

### Return type

[**\FlowHunt\Model\AnnotationReportRollupsResponse**](../Model/AnnotationReportRollupsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAnnotationReportSummary()`

```php
getAnnotationReportSummary($workspace_id, $domain_id, $event_from, $event_to, $evaluate_from, $evaluate_to): \FlowHunt\Model\AnnotationReportSummaryResponse
```

Get Annotation Report Summary

Return historical outcome counts selected by event and/or checkpoint dates.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: APIKeyHeader
$config = FlowHunt\Configuration::getDefaultConfiguration()->setApiKey('Api-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = FlowHunt\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Api-Key', 'Bearer');

// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\AmICitedAnnotationReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$event_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Annotation event date from
$event_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Annotation event date through
$evaluate_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Checkpoint date from
$evaluate_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Checkpoint date through

try {
    $result = $apiInstance->getAnnotationReportSummary($workspace_id, $domain_id, $event_from, $event_to, $evaluate_from, $evaluate_to);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnnotationReportsApi->getAnnotationReportSummary: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **event_from** | **\DateTime**| Annotation event date from | [optional] |
| **event_to** | **\DateTime**| Annotation event date through | [optional] |
| **evaluate_from** | **\DateTime**| Checkpoint date from | [optional] |
| **evaluate_to** | **\DateTime**| Checkpoint date through | [optional] |

### Return type

[**\FlowHunt\Model\AnnotationReportSummaryResponse**](../Model/AnnotationReportSummaryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
