# FlowHunt\AmICitedBacklinksApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createBacklink()**](AmICitedBacklinksApi.md#createBacklink) | **POST** /v2/amicited/domains/{domain_id}/backlinks | Create Backlink |
| [**createBacklinksBulk()**](AmICitedBacklinksApi.md#createBacklinksBulk) | **POST** /v2/amicited/domains/{domain_id}/backlinks/bulk | Create Backlinks Bulk |
| [**deleteBacklink()**](AmICitedBacklinksApi.md#deleteBacklink) | **DELETE** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Delete Backlink |
| [**getBacklink()**](AmICitedBacklinksApi.md#getBacklink) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Get Backlink |
| [**getBacklinkOrganicTimeseries()**](AmICitedBacklinksApi.md#getBacklinkOrganicTimeseries) | **GET** /v2/amicited/domains/{domain_id}/backlinks/organic-timeseries | Get Backlink Organic Timeseries |
| [**getBacklinkOrganicTotals()**](AmICitedBacklinksApi.md#getBacklinkOrganicTotals) | **GET** /v2/amicited/domains/{domain_id}/backlinks/organic-totals | Get Backlink Organic Totals |
| [**getBacklinkSourceMetrics()**](AmICitedBacklinksApi.md#getBacklinkSourceMetrics) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/source-metrics | Get Backlink Source Metrics |
| [**getBacklinkTraffic()**](AmICitedBacklinksApi.md#getBacklinkTraffic) | **GET** /v2/amicited/domains/{domain_id}/backlinks/traffic | Get Backlink Traffic |
| [**getChecks()**](AmICitedBacklinksApi.md#getChecks) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/checks | Get Checks |
| [**getDailyStatus()**](AmICitedBacklinksApi.md#getDailyStatus) | **GET** /v2/amicited/domains/{domain_id}/backlinks/daily | Get Daily Status |
| [**listBacklinks()**](AmICitedBacklinksApi.md#listBacklinks) | **GET** /v2/amicited/domains/{domain_id}/backlinks | List Backlinks |
| [**pauseBacklink()**](AmICitedBacklinksApi.md#pauseBacklink) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/pause | Pause Backlink |
| [**refreshBacklinkSourceMetrics()**](AmICitedBacklinksApi.md#refreshBacklinkSourceMetrics) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/source-metrics/refresh | Refresh Backlink Source Metrics |
| [**requestCheck()**](AmICitedBacklinksApi.md#requestCheck) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/check | Request Check |
| [**resumeBacklink()**](AmICitedBacklinksApi.md#resumeBacklink) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/resume | Resume Backlink |
| [**updateBacklink()**](AmICitedBacklinksApi.md#updateBacklink) | **PATCH** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Update Backlink |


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
getBacklinkOrganicTimeseries($domain_id, $start_date, $end_date, $workspace_id): \FlowHunt\Model\BacklinkOrganicTimeseriesResponse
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

try {
    $result = $apiInstance->getBacklinkOrganicTimeseries($domain_id, $start_date, $end_date, $workspace_id);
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

## `listBacklinks()`

```php
listBacklinks($domain_id, $workspace_id, $status, $issue, $enabled, $search, $sort, $sort_order, $page, $page_size): \FlowHunt\Model\BacklinkListResponse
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
$issue = new \FlowHunt\Model\\FlowHunt\Model\BacklinkIssue(); // \FlowHunt\Model\BacklinkIssue | Observed issue
$enabled = True; // bool | Monitoring switched on
$search = 'search_example'; // string | Source, destination or anchor substring
$sort = new \FlowHunt\Model\\FlowHunt\Model\BacklinkSort(); // \FlowHunt\Model\BacklinkSort | Ordering
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\BacklinkSortOrder(); // \FlowHunt\Model\BacklinkSortOrder | Ordering direction
$page = 1; // int
$page_size = 50; // int

try {
    $result = $apiInstance->listBacklinks($domain_id, $workspace_id, $status, $issue, $enabled, $search, $sort, $sort_order, $page, $page_size);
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
| **issue** | [**\FlowHunt\Model\BacklinkIssue**](../Model/.md)| Observed issue | [optional] |
| **enabled** | **bool**| Monitoring switched on | [optional] |
| **search** | **string**| Source, destination or anchor substring | [optional] |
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
