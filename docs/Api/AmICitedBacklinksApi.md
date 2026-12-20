# FlowHunt\AmICitedBacklinksApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**bulkBacklinkAction()**](AmICitedBacklinksApi.md#bulkBacklinkAction) | **POST** /v2/amicited/domains/{domain_id}/backlinks/bulk-action | Bulk Backlink Action |
| [**createBacklink()**](AmICitedBacklinksApi.md#createBacklink) | **POST** /v2/amicited/domains/{domain_id}/backlinks | Create Backlink |
| [**createBacklinksBulk()**](AmICitedBacklinksApi.md#createBacklinksBulk) | **POST** /v2/amicited/domains/{domain_id}/backlinks/bulk | Create Backlinks Bulk |
| [**deleteBacklink()**](AmICitedBacklinksApi.md#deleteBacklink) | **DELETE** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Delete Backlink |
| [**getBacklink()**](AmICitedBacklinksApi.md#getBacklink) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Get Backlink |
| [**getBacklinkOrganicTimeseries()**](AmICitedBacklinksApi.md#getBacklinkOrganicTimeseries) | **GET** /v2/amicited/domains/{domain_id}/backlinks/organic-timeseries | Get Backlink Organic Timeseries |
| [**getBacklinkOrganicTotals()**](AmICitedBacklinksApi.md#getBacklinkOrganicTotals) | **GET** /v2/amicited/domains/{domain_id}/backlinks/organic-totals | Get Backlink Organic Totals |
| [**getBacklinkSourceMetrics()**](AmICitedBacklinksApi.md#getBacklinkSourceMetrics) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/source-metrics | Get Backlink Source Metrics |
| [**getBacklinkStatistics()**](AmICitedBacklinksApi.md#getBacklinkStatistics) | **GET** /v2/amicited/domains/{domain_id}/backlinks/statistics | Get Backlink Statistics |
| [**getBacklinkStatusHistory()**](AmICitedBacklinksApi.md#getBacklinkStatusHistory) | **GET** /v2/amicited/domains/{domain_id}/backlinks/status-history | Get Backlink Status History |
| [**getBacklinkTraffic()**](AmICitedBacklinksApi.md#getBacklinkTraffic) | **GET** /v2/amicited/domains/{domain_id}/backlinks/traffic | Get Backlink Traffic |
| [**getChecks()**](AmICitedBacklinksApi.md#getChecks) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/checks | Get Checks |
| [**getDailyStatus()**](AmICitedBacklinksApi.md#getDailyStatus) | **GET** /v2/amicited/domains/{domain_id}/backlinks/daily | Get Daily Status |
| [**listBacklinkIds()**](AmICitedBacklinksApi.md#listBacklinkIds) | **GET** /v2/amicited/domains/{domain_id}/backlinks/ids | List Backlink Ids |
| [**listBacklinks()**](AmICitedBacklinksApi.md#listBacklinks) | **GET** /v2/amicited/domains/{domain_id}/backlinks | List Backlinks |
| [**pauseBacklink()**](AmICitedBacklinksApi.md#pauseBacklink) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/pause | Pause Backlink |
| [**refreshBacklinkSourceMetrics()**](AmICitedBacklinksApi.md#refreshBacklinkSourceMetrics) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/source-metrics/refresh | Refresh Backlink Source Metrics |
| [**requestCheck()**](AmICitedBacklinksApi.md#requestCheck) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/check | Request Check |
| [**resumeBacklink()**](AmICitedBacklinksApi.md#resumeBacklink) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/resume | Resume Backlink |
| [**updateBacklink()**](AmICitedBacklinksApi.md#updateBacklink) | **PATCH** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Update Backlink |


## `bulkBacklinkAction()`

```php
bulkBacklinkAction($domain_id, $workspace_id, $backlink_bulk_action_request): \FlowHunt\Model\BacklinkBulkActionResponse
```

Bulk Backlink Action

Check, pause, resume, re-schedule or delete the named backlinks.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$backlink_bulk_action_request = new \FlowHunt\Model\BacklinkBulkActionRequest(); // \FlowHunt\Model\BacklinkBulkActionRequest

try {
    $result = $apiInstance->bulkBacklinkAction($domain_id, $workspace_id, $backlink_bulk_action_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->bulkBacklinkAction: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **backlink_bulk_action_request** | [**\FlowHunt\Model\BacklinkBulkActionRequest**](../Model/BacklinkBulkActionRequest.md)|  | |

### Return type

[**\FlowHunt\Model\BacklinkBulkActionResponse**](../Model/BacklinkBulkActionResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createBacklink()`

```php
createBacklink($domain_id, $workspace_id, $backlink_create_request): \FlowHunt\Model\BacklinkSchema
```

Create Backlink

Register one backlink for monitoring.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$backlink_create_request = new \FlowHunt\Model\BacklinkCreateRequest(); // \FlowHunt\Model\BacklinkCreateRequest

try {
    $result = $apiInstance->createBacklink($domain_id, $workspace_id, $backlink_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->createBacklink: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **backlink_create_request** | [**\FlowHunt\Model\BacklinkCreateRequest**](../Model/BacklinkCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\BacklinkSchema**](../Model/BacklinkSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createBacklinksBulk()`

```php
createBacklinksBulk($domain_id, $workspace_id, $backlink_bulk_create_request): \FlowHunt\Model\BacklinkBulkCreateResponse
```

Create Backlinks Bulk

Register multiple backlinks for monitoring.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$backlink_bulk_create_request = new \FlowHunt\Model\BacklinkBulkCreateRequest(); // \FlowHunt\Model\BacklinkBulkCreateRequest

try {
    $result = $apiInstance->createBacklinksBulk($domain_id, $workspace_id, $backlink_bulk_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->createBacklinksBulk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **backlink_bulk_create_request** | [**\FlowHunt\Model\BacklinkBulkCreateRequest**](../Model/BacklinkBulkCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\BacklinkBulkCreateResponse**](../Model/BacklinkBulkCreateResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteBacklink()`

```php
deleteBacklink($domain_id, $backlink_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Backlink

Delete a backlink monitor.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$backlink_id = 'backlink_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->deleteBacklink($domain_id, $backlink_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->deleteBacklink: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **backlink_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\Completed**](../Model/Completed.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBacklink()`

```php
getBacklink($domain_id, $backlink_id, $workspace_id): \FlowHunt\Model\BacklinkSchema
```

Get Backlink

Return one monitored backlink.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$backlink_id = 'backlink_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getBacklink($domain_id, $backlink_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->getBacklink: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **backlink_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\BacklinkSchema**](../Model/BacklinkSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBacklinkOrganicTimeseries()`

```php
getBacklinkOrganicTimeseries($domain_id, $start_date, $end_date, $workspace_id, $status, $issue, $enabled, $search, $added_from, $added_to, $change, $changed_from, $changed_to, $relevancy_min, $relevancy_max, $domain_rank_min, $domain_rank_max, $last_checked_from, $last_checked_to, $link_type, $fetch_method, $check_interval_seconds): \FlowHunt\Model\BacklinkOrganicTimeseriesResponse
```

Get Backlink Organic Timeseries

Return daily organic traffic to enabled backlink destinations.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$status = new \FlowHunt\Model\\FlowHunt\Model\BacklinkStatus(); // \FlowHunt\Model\BacklinkStatus
$issue = new \FlowHunt\Model\\FlowHunt\Model\Issue1(); // \FlowHunt\Model\Issue1
$enabled = True; // bool
$search = 'search_example'; // string
$added_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$added_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$change = new \FlowHunt\Model\\FlowHunt\Model\BacklinkChange(); // \FlowHunt\Model\BacklinkChange
$changed_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$changed_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$relevancy_min = 3.4; // float
$relevancy_max = 3.4; // float
$domain_rank_min = 56; // int
$domain_rank_max = 56; // int
$last_checked_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$last_checked_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$link_type = new \FlowHunt\Model\\FlowHunt\Model\BacklinkLinkTypeFilter(); // \FlowHunt\Model\BacklinkLinkTypeFilter
$fetch_method = new \FlowHunt\Model\\FlowHunt\Model\BacklinkFetchMethod(); // \FlowHunt\Model\BacklinkFetchMethod
$check_interval_seconds = 56; // int

try {
    $result = $apiInstance->getBacklinkOrganicTimeseries($domain_id, $start_date, $end_date, $workspace_id, $status, $issue, $enabled, $search, $added_from, $added_to, $change, $changed_from, $changed_to, $relevancy_min, $relevancy_max, $domain_rank_min, $domain_rank_max, $last_checked_from, $last_checked_to, $link_type, $fetch_method, $check_interval_seconds);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->getBacklinkOrganicTimeseries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**| Workspace scope | |
| **status** | [**\FlowHunt\Model\BacklinkStatus**](../Model/.md)|  | [optional] |
| **issue** | [**\FlowHunt\Model\Issue1**](../Model/.md)|  | [optional] |
| **enabled** | **bool**|  | [optional] |
| **search** | **string**|  | [optional] |
| **added_from** | **\DateTime**|  | [optional] |
| **added_to** | **\DateTime**|  | [optional] |
| **change** | [**\FlowHunt\Model\BacklinkChange**](../Model/.md)|  | [optional] |
| **changed_from** | **\DateTime**|  | [optional] |
| **changed_to** | **\DateTime**|  | [optional] |
| **relevancy_min** | **float**|  | [optional] |
| **relevancy_max** | **float**|  | [optional] |
| **domain_rank_min** | **int**|  | [optional] |
| **domain_rank_max** | **int**|  | [optional] |
| **last_checked_from** | **\DateTime**|  | [optional] |
| **last_checked_to** | **\DateTime**|  | [optional] |
| **link_type** | [**\FlowHunt\Model\BacklinkLinkTypeFilter**](../Model/.md)|  | [optional] |
| **fetch_method** | [**\FlowHunt\Model\BacklinkFetchMethod**](../Model/.md)|  | [optional] |
| **check_interval_seconds** | **int**|  | [optional] |

### Return type

[**\FlowHunt\Model\BacklinkOrganicTimeseriesResponse**](../Model/BacklinkOrganicTimeseriesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBacklinkOrganicTotals()`

```php
getBacklinkOrganicTotals($domain_id, $workspace_id): \FlowHunt\Model\BacklinkTrafficTotalsResponse
```

Get Backlink Organic Totals

Return recent organic clicks and impressions per backlink.  Uncapped where ``/traffic`` is capped: this costs one grouped page read per connected organic platform however many backlinks the domain has.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getBacklinkOrganicTotals($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->getBacklinkOrganicTotals: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\BacklinkTrafficTotalsResponse**](../Model/BacklinkTrafficTotalsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBacklinkSourceMetrics()`

```php
getBacklinkSourceMetrics($domain_id, $backlink_id, $workspace_id): \FlowHunt\Model\BacklinkSourceMetricsResponse
```

Get Backlink Source Metrics

Return DataForSEO metrics for a backlink's source URL.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$backlink_id = 'backlink_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getBacklinkSourceMetrics($domain_id, $backlink_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->getBacklinkSourceMetrics: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **backlink_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\BacklinkSourceMetricsResponse**](../Model/BacklinkSourceMetricsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBacklinkStatistics()`

```php
getBacklinkStatistics($domain_id, $start_date, $end_date, $workspace_id, $status, $issue, $enabled, $search, $added_from, $added_to, $change, $changed_from, $changed_to, $relevancy_min, $relevancy_max, $domain_rank_min, $domain_rank_max, $last_checked_from, $last_checked_to, $link_type, $fetch_method, $check_interval_seconds): \FlowHunt\Model\BacklinkStatisticsResponse
```

Get Backlink Statistics

Return links added, who added them and status changes over a window.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$status = new \FlowHunt\Model\\FlowHunt\Model\BacklinkStatus(); // \FlowHunt\Model\BacklinkStatus
$issue = new \FlowHunt\Model\\FlowHunt\Model\Issue1(); // \FlowHunt\Model\Issue1
$enabled = True; // bool
$search = 'search_example'; // string
$added_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$added_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$change = new \FlowHunt\Model\\FlowHunt\Model\BacklinkChange(); // \FlowHunt\Model\BacklinkChange
$changed_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$changed_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$relevancy_min = 3.4; // float
$relevancy_max = 3.4; // float
$domain_rank_min = 56; // int
$domain_rank_max = 56; // int
$last_checked_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$last_checked_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$link_type = new \FlowHunt\Model\\FlowHunt\Model\BacklinkLinkTypeFilter(); // \FlowHunt\Model\BacklinkLinkTypeFilter
$fetch_method = new \FlowHunt\Model\\FlowHunt\Model\BacklinkFetchMethod(); // \FlowHunt\Model\BacklinkFetchMethod
$check_interval_seconds = 56; // int

try {
    $result = $apiInstance->getBacklinkStatistics($domain_id, $start_date, $end_date, $workspace_id, $status, $issue, $enabled, $search, $added_from, $added_to, $change, $changed_from, $changed_to, $relevancy_min, $relevancy_max, $domain_rank_min, $domain_rank_max, $last_checked_from, $last_checked_to, $link_type, $fetch_method, $check_interval_seconds);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->getBacklinkStatistics: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**| Workspace scope | |
| **status** | [**\FlowHunt\Model\BacklinkStatus**](../Model/.md)|  | [optional] |
| **issue** | [**\FlowHunt\Model\Issue1**](../Model/.md)|  | [optional] |
| **enabled** | **bool**|  | [optional] |
| **search** | **string**|  | [optional] |
| **added_from** | **\DateTime**|  | [optional] |
| **added_to** | **\DateTime**|  | [optional] |
| **change** | [**\FlowHunt\Model\BacklinkChange**](../Model/.md)|  | [optional] |
| **changed_from** | **\DateTime**|  | [optional] |
| **changed_to** | **\DateTime**|  | [optional] |
| **relevancy_min** | **float**|  | [optional] |
| **relevancy_max** | **float**|  | [optional] |
| **domain_rank_min** | **int**|  | [optional] |
| **domain_rank_max** | **int**|  | [optional] |
| **last_checked_from** | **\DateTime**|  | [optional] |
| **last_checked_to** | **\DateTime**|  | [optional] |
| **link_type** | [**\FlowHunt\Model\BacklinkLinkTypeFilter**](../Model/.md)|  | [optional] |
| **fetch_method** | [**\FlowHunt\Model\BacklinkFetchMethod**](../Model/.md)|  | [optional] |
| **check_interval_seconds** | **int**|  | [optional] |

### Return type

[**\FlowHunt\Model\BacklinkStatisticsResponse**](../Model/BacklinkStatisticsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBacklinkStatusHistory()`

```php
getBacklinkStatusHistory($domain_id, $start_date, $end_date, $workspace_id, $status, $issue, $enabled, $search, $added_from, $added_to, $change, $changed_from, $changed_to, $relevancy_min, $relevancy_max, $domain_rank_min, $domain_rank_max, $last_checked_from, $last_checked_to, $link_type, $fetch_method, $check_interval_seconds): \FlowHunt\Model\BacklinkStatusHistoryResponse
```

Get Backlink Status History

Return daily backlink counts by status and status-change events.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$status = new \FlowHunt\Model\\FlowHunt\Model\BacklinkStatus(); // \FlowHunt\Model\BacklinkStatus
$issue = new \FlowHunt\Model\\FlowHunt\Model\Issue1(); // \FlowHunt\Model\Issue1
$enabled = True; // bool
$search = 'search_example'; // string
$added_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$added_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$change = new \FlowHunt\Model\\FlowHunt\Model\BacklinkChange(); // \FlowHunt\Model\BacklinkChange
$changed_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$changed_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$relevancy_min = 3.4; // float
$relevancy_max = 3.4; // float
$domain_rank_min = 56; // int
$domain_rank_max = 56; // int
$last_checked_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$last_checked_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$link_type = new \FlowHunt\Model\\FlowHunt\Model\BacklinkLinkTypeFilter(); // \FlowHunt\Model\BacklinkLinkTypeFilter
$fetch_method = new \FlowHunt\Model\\FlowHunt\Model\BacklinkFetchMethod(); // \FlowHunt\Model\BacklinkFetchMethod
$check_interval_seconds = 56; // int

try {
    $result = $apiInstance->getBacklinkStatusHistory($domain_id, $start_date, $end_date, $workspace_id, $status, $issue, $enabled, $search, $added_from, $added_to, $change, $changed_from, $changed_to, $relevancy_min, $relevancy_max, $domain_rank_min, $domain_rank_max, $last_checked_from, $last_checked_to, $link_type, $fetch_method, $check_interval_seconds);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->getBacklinkStatusHistory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**| Workspace scope | |
| **status** | [**\FlowHunt\Model\BacklinkStatus**](../Model/.md)|  | [optional] |
| **issue** | [**\FlowHunt\Model\Issue1**](../Model/.md)|  | [optional] |
| **enabled** | **bool**|  | [optional] |
| **search** | **string**|  | [optional] |
| **added_from** | **\DateTime**|  | [optional] |
| **added_to** | **\DateTime**|  | [optional] |
| **change** | [**\FlowHunt\Model\BacklinkChange**](../Model/.md)|  | [optional] |
| **changed_from** | **\DateTime**|  | [optional] |
| **changed_to** | **\DateTime**|  | [optional] |
| **relevancy_min** | **float**|  | [optional] |
| **relevancy_max** | **float**|  | [optional] |
| **domain_rank_min** | **int**|  | [optional] |
| **domain_rank_max** | **int**|  | [optional] |
| **last_checked_from** | **\DateTime**|  | [optional] |
| **last_checked_to** | **\DateTime**|  | [optional] |
| **link_type** | [**\FlowHunt\Model\BacklinkLinkTypeFilter**](../Model/.md)|  | [optional] |
| **fetch_method** | [**\FlowHunt\Model\BacklinkFetchMethod**](../Model/.md)|  | [optional] |
| **check_interval_seconds** | **int**|  | [optional] |

### Return type

[**\FlowHunt\Model\BacklinkStatusHistoryResponse**](../Model/BacklinkStatusHistoryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBacklinkTraffic()`

```php
getBacklinkTraffic($domain_id, $backlink_id, $workspace_id): \FlowHunt\Model\BacklinkTrafficResponse
```

Get Backlink Traffic

Return organic traffic around each backlink's creation date.  Capped by the controller because each id scans the warehouse once per connected organic platform, so an uncapped table page could fan out without bound.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$backlink_id = array('backlink_id_example'); // string[]
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getBacklinkTraffic($domain_id, $backlink_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->getBacklinkTraffic: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **backlink_id** | [**string[]**](../Model/string.md)|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\BacklinkTrafficResponse**](../Model/BacklinkTrafficResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getChecks()`

```php
getChecks($domain_id, $backlink_id, $workspace_id, $limit, $offset): \FlowHunt\Model\BacklinkChecksResponse
```

Get Checks

Return a backlink's check history.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$backlink_id = 'backlink_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$limit = 20; // int
$offset = 0; // int

try {
    $result = $apiInstance->getChecks($domain_id, $backlink_id, $workspace_id, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->getChecks: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **backlink_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **limit** | **int**|  | [optional] [default to 20] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\FlowHunt\Model\BacklinkChecksResponse**](../Model/BacklinkChecksResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getDailyStatus()`

```php
getDailyStatus($domain_id, $workspace_id, $days): \FlowHunt\Model\BacklinkDailyStatusResponse
```

Get Daily Status

Return daily backlink status counts for a domain.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$days = 30; // int

try {
    $result = $apiInstance->getDailyStatus($domain_id, $workspace_id, $days);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->getDailyStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **days** | **int**|  | [optional] [default to 30] |

### Return type

[**\FlowHunt\Model\BacklinkDailyStatusResponse**](../Model/BacklinkDailyStatusResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listBacklinkIds()`

```php
listBacklinkIds($domain_id, $workspace_id, $status, $issue, $enabled, $search, $added_from, $added_to, $change, $changed_from, $changed_to, $relevancy_min, $relevancy_max, $domain_rank_min, $domain_rank_max, $last_checked_from, $last_checked_to, $link_type, $fetch_method, $check_interval_seconds, $sort, $sort_order, $page, $page_size): \FlowHunt\Model\BacklinkIdsResponse
```

List Backlink Ids

Return every id matching the table's filters, up to the bulk ceiling.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$status = new \FlowHunt\Model\\FlowHunt\Model\BacklinkStatus(); // \FlowHunt\Model\BacklinkStatus | Current status
$issue = new \FlowHunt\Model\\FlowHunt\Model\Issue(); // \FlowHunt\Model\Issue | Observed issue or any non-empty issue list
$enabled = True; // bool | Monitoring switched on
$search = 'search_example'; // string | Source, destination or anchor substring
$added_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Added on or after
$added_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Added on or before
$change = new \FlowHunt\Model\\FlowHunt\Model\BacklinkChange(); // \FlowHunt\Model\BacklinkChange | A status change recorded by a check
$changed_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Changed on or after
$changed_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Changed on or before
$relevancy_min = 3.4; // float
$relevancy_max = 3.4; // float
$domain_rank_min = 56; // int | Source domain rank at least
$domain_rank_max = 56; // int | Source domain rank at most
$last_checked_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Checked on or after
$last_checked_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Checked on or before
$link_type = new \FlowHunt\Model\\FlowHunt\Model\BacklinkLinkTypeFilter(); // \FlowHunt\Model\BacklinkLinkTypeFilter | Rel the link was last seen with
$fetch_method = new \FlowHunt\Model\\FlowHunt\Model\BacklinkFetchMethod(); // \FlowHunt\Model\BacklinkFetchMethod | How the last check read the source page
$check_interval_seconds = 56; // int
$sort = new \FlowHunt\Model\\FlowHunt\Model\BacklinkSort(); // \FlowHunt\Model\BacklinkSort | Ordering
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\BacklinkSortOrder(); // \FlowHunt\Model\BacklinkSortOrder | Ordering direction
$page = 1; // int
$page_size = 50; // int

try {
    $result = $apiInstance->listBacklinkIds($domain_id, $workspace_id, $status, $issue, $enabled, $search, $added_from, $added_to, $change, $changed_from, $changed_to, $relevancy_min, $relevancy_max, $domain_rank_min, $domain_rank_max, $last_checked_from, $last_checked_to, $link_type, $fetch_method, $check_interval_seconds, $sort, $sort_order, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->listBacklinkIds: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **status** | [**\FlowHunt\Model\BacklinkStatus**](../Model/.md)| Current status | [optional] |
| **issue** | [**\FlowHunt\Model\Issue**](../Model/.md)| Observed issue or any non-empty issue list | [optional] |
| **enabled** | **bool**| Monitoring switched on | [optional] |
| **search** | **string**| Source, destination or anchor substring | [optional] |
| **added_from** | **\DateTime**| Added on or after | [optional] |
| **added_to** | **\DateTime**| Added on or before | [optional] |
| **change** | [**\FlowHunt\Model\BacklinkChange**](../Model/.md)| A status change recorded by a check | [optional] |
| **changed_from** | **\DateTime**| Changed on or after | [optional] |
| **changed_to** | **\DateTime**| Changed on or before | [optional] |
| **relevancy_min** | **float**|  | [optional] |
| **relevancy_max** | **float**|  | [optional] |
| **domain_rank_min** | **int**| Source domain rank at least | [optional] |
| **domain_rank_max** | **int**| Source domain rank at most | [optional] |
| **last_checked_from** | **\DateTime**| Checked on or after | [optional] |
| **last_checked_to** | **\DateTime**| Checked on or before | [optional] |
| **link_type** | [**\FlowHunt\Model\BacklinkLinkTypeFilter**](../Model/.md)| Rel the link was last seen with | [optional] |
| **fetch_method** | [**\FlowHunt\Model\BacklinkFetchMethod**](../Model/.md)| How the last check read the source page | [optional] |
| **check_interval_seconds** | **int**|  | [optional] |
| **sort** | [**\FlowHunt\Model\BacklinkSort**](../Model/.md)| Ordering | [optional] |
| **sort_order** | [**\FlowHunt\Model\BacklinkSortOrder**](../Model/.md)| Ordering direction | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **page_size** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\BacklinkIdsResponse**](../Model/BacklinkIdsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listBacklinks()`

```php
listBacklinks($domain_id, $workspace_id, $status, $issue, $enabled, $search, $added_from, $added_to, $change, $changed_from, $changed_to, $relevancy_min, $relevancy_max, $domain_rank_min, $domain_rank_max, $last_checked_from, $last_checked_to, $link_type, $fetch_method, $check_interval_seconds, $sort, $sort_order, $page, $page_size): \FlowHunt\Model\BacklinkListResponse
```

List Backlinks

Return one filtered page of monitored backlinks for a domain.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$status = new \FlowHunt\Model\\FlowHunt\Model\BacklinkStatus(); // \FlowHunt\Model\BacklinkStatus | Current status
$issue = new \FlowHunt\Model\\FlowHunt\Model\Issue(); // \FlowHunt\Model\Issue | Observed issue or any non-empty issue list
$enabled = True; // bool | Monitoring switched on
$search = 'search_example'; // string | Source, destination or anchor substring
$added_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Added on or after
$added_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Added on or before
$change = new \FlowHunt\Model\\FlowHunt\Model\BacklinkChange(); // \FlowHunt\Model\BacklinkChange | A status change recorded by a check
$changed_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Changed on or after
$changed_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Changed on or before
$relevancy_min = 3.4; // float
$relevancy_max = 3.4; // float
$domain_rank_min = 56; // int | Source domain rank at least
$domain_rank_max = 56; // int | Source domain rank at most
$last_checked_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Checked on or after
$last_checked_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Checked on or before
$link_type = new \FlowHunt\Model\\FlowHunt\Model\BacklinkLinkTypeFilter(); // \FlowHunt\Model\BacklinkLinkTypeFilter | Rel the link was last seen with
$fetch_method = new \FlowHunt\Model\\FlowHunt\Model\BacklinkFetchMethod(); // \FlowHunt\Model\BacklinkFetchMethod | How the last check read the source page
$check_interval_seconds = 56; // int
$sort = new \FlowHunt\Model\\FlowHunt\Model\BacklinkSort(); // \FlowHunt\Model\BacklinkSort | Ordering
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\BacklinkSortOrder(); // \FlowHunt\Model\BacklinkSortOrder | Ordering direction
$page = 1; // int
$page_size = 50; // int

try {
    $result = $apiInstance->listBacklinks($domain_id, $workspace_id, $status, $issue, $enabled, $search, $added_from, $added_to, $change, $changed_from, $changed_to, $relevancy_min, $relevancy_max, $domain_rank_min, $domain_rank_max, $last_checked_from, $last_checked_to, $link_type, $fetch_method, $check_interval_seconds, $sort, $sort_order, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->listBacklinks: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **status** | [**\FlowHunt\Model\BacklinkStatus**](../Model/.md)| Current status | [optional] |
| **issue** | [**\FlowHunt\Model\Issue**](../Model/.md)| Observed issue or any non-empty issue list | [optional] |
| **enabled** | **bool**| Monitoring switched on | [optional] |
| **search** | **string**| Source, destination or anchor substring | [optional] |
| **added_from** | **\DateTime**| Added on or after | [optional] |
| **added_to** | **\DateTime**| Added on or before | [optional] |
| **change** | [**\FlowHunt\Model\BacklinkChange**](../Model/.md)| A status change recorded by a check | [optional] |
| **changed_from** | **\DateTime**| Changed on or after | [optional] |
| **changed_to** | **\DateTime**| Changed on or before | [optional] |
| **relevancy_min** | **float**|  | [optional] |
| **relevancy_max** | **float**|  | [optional] |
| **domain_rank_min** | **int**| Source domain rank at least | [optional] |
| **domain_rank_max** | **int**| Source domain rank at most | [optional] |
| **last_checked_from** | **\DateTime**| Checked on or after | [optional] |
| **last_checked_to** | **\DateTime**| Checked on or before | [optional] |
| **link_type** | [**\FlowHunt\Model\BacklinkLinkTypeFilter**](../Model/.md)| Rel the link was last seen with | [optional] |
| **fetch_method** | [**\FlowHunt\Model\BacklinkFetchMethod**](../Model/.md)| How the last check read the source page | [optional] |
| **check_interval_seconds** | **int**|  | [optional] |
| **sort** | [**\FlowHunt\Model\BacklinkSort**](../Model/.md)| Ordering | [optional] |
| **sort_order** | [**\FlowHunt\Model\BacklinkSortOrder**](../Model/.md)| Ordering direction | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **page_size** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\BacklinkListResponse**](../Model/BacklinkListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `pauseBacklink()`

```php
pauseBacklink($domain_id, $backlink_id, $workspace_id): \FlowHunt\Model\BacklinkSchema
```

Pause Backlink

Pause backlink monitoring.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$backlink_id = 'backlink_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->pauseBacklink($domain_id, $backlink_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->pauseBacklink: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **backlink_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\BacklinkSchema**](../Model/BacklinkSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `refreshBacklinkSourceMetrics()`

```php
refreshBacklinkSourceMetrics($domain_id, $backlink_id, $workspace_id, $force): \FlowHunt\Model\BacklinkSourceMetricsRefreshResponse
```

Refresh Backlink Source Metrics

Queue an asynchronous DataForSEO source URL refresh.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$backlink_id = 'backlink_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$force = false; // bool

try {
    $result = $apiInstance->refreshBacklinkSourceMetrics($domain_id, $backlink_id, $workspace_id, $force);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->refreshBacklinkSourceMetrics: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **backlink_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **force** | **bool**|  | [optional] [default to false] |

### Return type

[**\FlowHunt\Model\BacklinkSourceMetricsRefreshResponse**](../Model/BacklinkSourceMetricsRefreshResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `requestCheck()`

```php
requestCheck($domain_id, $backlink_id, $workspace_id): \FlowHunt\Model\BacklinkSchema
```

Request Check

Schedule an immediate backlink check.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$backlink_id = 'backlink_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->requestCheck($domain_id, $backlink_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->requestCheck: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **backlink_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\BacklinkSchema**](../Model/BacklinkSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `resumeBacklink()`

```php
resumeBacklink($domain_id, $backlink_id, $workspace_id): \FlowHunt\Model\BacklinkSchema
```

Resume Backlink

Resume backlink monitoring.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$backlink_id = 'backlink_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->resumeBacklink($domain_id, $backlink_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->resumeBacklink: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **backlink_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\BacklinkSchema**](../Model/BacklinkSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateBacklink()`

```php
updateBacklink($domain_id, $backlink_id, $workspace_id, $backlink_update_request): \FlowHunt\Model\BacklinkSchema
```

Update Backlink

Update a backlink monitor's mutable settings.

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


$apiInstance = new FlowHunt\Api\AmICitedBacklinksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$backlink_id = 'backlink_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$backlink_update_request = new \FlowHunt\Model\BacklinkUpdateRequest(); // \FlowHunt\Model\BacklinkUpdateRequest

try {
    $result = $apiInstance->updateBacklink($domain_id, $backlink_id, $workspace_id, $backlink_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBacklinksApi->updateBacklink: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **backlink_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **backlink_update_request** | [**\FlowHunt\Model\BacklinkUpdateRequest**](../Model/BacklinkUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\BacklinkSchema**](../Model/BacklinkSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
