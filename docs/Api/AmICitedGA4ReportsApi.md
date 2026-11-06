# FlowHunt\AmICitedGA4ReportsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAcquisitionQueries()**](AmICitedGA4ReportsApi.md#getAcquisitionQueries) | **GET** /v2/amicited/ga4-reports/acquisition-revenue/queries | Get Acquisition Queries |
| [**getAcquisitionRevenue()**](AmICitedGA4ReportsApi.md#getAcquisitionRevenue) | **GET** /v2/amicited/ga4-reports/acquisition-revenue | Get Acquisition Revenue |
| [**getCampaignPerformanceTimeSeries()**](AmICitedGA4ReportsApi.md#getCampaignPerformanceTimeSeries) | **GET** /v2/amicited/ga4-reports/campaign-performance/time-series | Get Campaign Performance Time Series |
| [**getConversionsLocationTimeSeries()**](AmICitedGA4ReportsApi.md#getConversionsLocationTimeSeries) | **GET** /v2/amicited/ga4-reports/conversions-location/time-series | Get Conversions Location Time Series |
| [**getGa4Attribution()**](AmICitedGA4ReportsApi.md#getGa4Attribution) | **GET** /v2/amicited/ga4-reports/attribution | Get Ga4 Attribution |
| [**getGa4CampaignPerformance()**](AmICitedGA4ReportsApi.md#getGa4CampaignPerformance) | **GET** /v2/amicited/ga4-reports/campaign-performance | Get Ga4 Campaign Performance |
| [**getGa4ConversionsLocation()**](AmICitedGA4ReportsApi.md#getGa4ConversionsLocation) | **GET** /v2/amicited/ga4-reports/conversions-location | Get Ga4 Conversions Location |
| [**getGa4LandingPages()**](AmICitedGA4ReportsApi.md#getGa4LandingPages) | **GET** /v2/amicited/ga4-reports/landing-pages | Get Ga4 Landing Pages |
| [**getLandingPageTimeSeries()**](AmICitedGA4ReportsApi.md#getLandingPageTimeSeries) | **GET** /v2/amicited/ga4-reports/landing-pages/time-series | Get Landing Page Time Series |


## `getAcquisitionQueries()`

```php
getAcquisitionQueries($workspace_id, $domain_id, $start_date, $end_date, $outcome_window_days, $pages): \FlowHunt\Model\AmICitedGA4AcquisitionQueriesResponse
```

Get Acquisition Queries

Return organic queries carrying their share of acquisition value.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4ReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$outcome_window_days = 90; // int
$pages = array('pages_example'); // string[]

try {
    $result = $apiInstance->getAcquisitionQueries($workspace_id, $domain_id, $start_date, $end_date, $outcome_window_days, $pages);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4ReportsApi->getAcquisitionQueries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **outcome_window_days** | **int**|  | [optional] [default to 90] |
| **pages** | [**string[]**](../Model/string.md)|  | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedGA4AcquisitionQueriesResponse**](../Model/AmICitedGA4AcquisitionQueriesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAcquisitionRevenue()`

```php
getAcquisitionRevenue($workspace_id, $domain_id, $start_date, $end_date, $outcome_window_days, $channels, $pages): \FlowHunt\Model\AmICitedGA4AcquisitionRevenueResponse
```

Get Acquisition Revenue

Return entry URLs ranked by what their acquired visitors bought.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4ReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$outcome_window_days = 90; // int
$channels = array('channels_example'); // string[]
$pages = array('pages_example'); // string[]

try {
    $result = $apiInstance->getAcquisitionRevenue($workspace_id, $domain_id, $start_date, $end_date, $outcome_window_days, $channels, $pages);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4ReportsApi->getAcquisitionRevenue: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **outcome_window_days** | **int**|  | [optional] [default to 90] |
| **channels** | [**string[]**](../Model/string.md)|  | [optional] |
| **pages** | [**string[]**](../Model/string.md)|  | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedGA4AcquisitionRevenueResponse**](../Model/AmICitedGA4AcquisitionRevenueResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCampaignPerformanceTimeSeries()`

```php
getCampaignPerformanceTimeSeries($workspace_id, $domain_id, $start_date, $end_date, $campaign_ids): \FlowHunt\Model\AmICitedGA4CampaignPerformanceTimeSeriesResponse
```

Get Campaign Performance Time Series

Return daily, reporting-currency campaign performance figures.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4ReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$campaign_ids = array('campaign_ids_example'); // string[]

try {
    $result = $apiInstance->getCampaignPerformanceTimeSeries($workspace_id, $domain_id, $start_date, $end_date, $campaign_ids);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4ReportsApi->getCampaignPerformanceTimeSeries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **campaign_ids** | [**string[]**](../Model/string.md)|  | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedGA4CampaignPerformanceTimeSeriesResponse**](../Model/AmICitedGA4CampaignPerformanceTimeSeriesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getConversionsLocationTimeSeries()`

```php
getConversionsLocationTimeSeries($workspace_id, $domain_id, $start_date, $end_date, $country_codes): \FlowHunt\Model\AmICitedGA4ConversionsLocationTimeSeriesResponse
```

Get Conversions Location Time Series

Return daily, reporting-currency conversion-location figures.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4ReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$country_codes = array('country_codes_example'); // string[]

try {
    $result = $apiInstance->getConversionsLocationTimeSeries($workspace_id, $domain_id, $start_date, $end_date, $country_codes);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4ReportsApi->getConversionsLocationTimeSeries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **country_codes** | [**string[]**](../Model/string.md)|  | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedGA4ConversionsLocationTimeSeriesResponse**](../Model/AmICitedGA4ConversionsLocationTimeSeriesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGa4Attribution()`

```php
getGa4Attribution($workspace_id, $domain_id, $start_date, $end_date, $model): \FlowHunt\Model\AmICitedGA4ReportResponse
```

Get Ga4 Attribution

Return one partition-bounded GA4 summary report.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4ReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$model = 'last_touch'; // string

try {
    $result = $apiInstance->getGa4Attribution($workspace_id, $domain_id, $start_date, $end_date, $model);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4ReportsApi->getGa4Attribution: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **model** | **string**|  | [optional] [default to &#39;last_touch&#39;] |

### Return type

[**\FlowHunt\Model\AmICitedGA4ReportResponse**](../Model/AmICitedGA4ReportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGa4CampaignPerformance()`

```php
getGa4CampaignPerformance($workspace_id, $domain_id, $start_date, $end_date, $model): \FlowHunt\Model\AmICitedGA4ReportResponse
```

Get Ga4 Campaign Performance

Return one partition-bounded GA4 summary report.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4ReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$model = 'last_touch'; // string

try {
    $result = $apiInstance->getGa4CampaignPerformance($workspace_id, $domain_id, $start_date, $end_date, $model);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4ReportsApi->getGa4CampaignPerformance: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **model** | **string**|  | [optional] [default to &#39;last_touch&#39;] |

### Return type

[**\FlowHunt\Model\AmICitedGA4ReportResponse**](../Model/AmICitedGA4ReportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGa4ConversionsLocation()`

```php
getGa4ConversionsLocation($workspace_id, $domain_id, $start_date, $end_date, $model): \FlowHunt\Model\AmICitedGA4ReportResponse
```

Get Ga4 Conversions Location

Return one partition-bounded GA4 summary report.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4ReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$model = 'last_touch'; // string

try {
    $result = $apiInstance->getGa4ConversionsLocation($workspace_id, $domain_id, $start_date, $end_date, $model);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4ReportsApi->getGa4ConversionsLocation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **model** | **string**|  | [optional] [default to &#39;last_touch&#39;] |

### Return type

[**\FlowHunt\Model\AmICitedGA4ReportResponse**](../Model/AmICitedGA4ReportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGa4LandingPages()`

```php
getGa4LandingPages($workspace_id, $domain_id, $start_date, $end_date, $model): \FlowHunt\Model\AmICitedGA4ReportResponse
```

Get Ga4 Landing Pages

Return one partition-bounded GA4 summary report.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4ReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$model = 'last_touch'; // string

try {
    $result = $apiInstance->getGa4LandingPages($workspace_id, $domain_id, $start_date, $end_date, $model);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4ReportsApi->getGa4LandingPages: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **model** | **string**|  | [optional] [default to &#39;last_touch&#39;] |

### Return type

[**\FlowHunt\Model\AmICitedGA4ReportResponse**](../Model/AmICitedGA4ReportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getLandingPageTimeSeries()`

```php
getLandingPageTimeSeries($workspace_id, $domain_id, $start_date, $end_date, $pages): \FlowHunt\Model\AmICitedGA4LandingPageTimeSeriesResponse
```

Get Landing Page Time Series

Return daily, reporting-currency landing-page figures.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4ReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$pages = array('pages_example'); // string[]

try {
    $result = $apiInstance->getLandingPageTimeSeries($workspace_id, $domain_id, $start_date, $end_date, $pages);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4ReportsApi->getLandingPageTimeSeries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **pages** | [**string[]**](../Model/string.md)|  | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedGA4LandingPageTimeSeriesResponse**](../Model/AmICitedGA4LandingPageTimeSeriesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
