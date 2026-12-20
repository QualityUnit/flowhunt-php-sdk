# FlowHunt\AmICitedGoogleSearchConsoleApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**deleteGscSitemap()**](AmICitedGoogleSearchConsoleApi.md#deleteGscSitemap) | **DELETE** /v2/amicited/google-search-platform/sitemaps | Delete Gsc Sitemap |
| [**getGscAdvancedReport()**](AmICitedGoogleSearchConsoleApi.md#getGscAdvancedReport) | **GET** /v2/amicited/google-search-platform/advanced | Get Gsc Advanced Report |
| [**getGscCountries()**](AmICitedGoogleSearchConsoleApi.md#getGscCountries) | **GET** /v2/amicited/google-search-platform/countries | Get Gsc Countries |
| [**getGscCountryInsights()**](AmICitedGoogleSearchConsoleApi.md#getGscCountryInsights) | **GET** /v2/amicited/google-search-platform/countries/insights | Get Gsc Country Insights |
| [**getGscDevices()**](AmICitedGoogleSearchConsoleApi.md#getGscDevices) | **GET** /v2/amicited/google-search-platform/devices | Get Gsc Devices |
| [**getGscDirectories()**](AmICitedGoogleSearchConsoleApi.md#getGscDirectories) | **GET** /v2/amicited/google-search-platform/directories | Get Gsc Directories |
| [**getGscHourlyInsight()**](AmICitedGoogleSearchConsoleApi.md#getGscHourlyInsight) | **GET** /v2/amicited/google-search-platform/hourly-insights | Get Gsc Hourly Insight |
| [**getGscIndexCoverage()**](AmICitedGoogleSearchConsoleApi.md#getGscIndexCoverage) | **GET** /v2/amicited/google-search-platform/index-coverage | Get Gsc Index Coverage |
| [**getGscOverview()**](AmICitedGoogleSearchConsoleApi.md#getGscOverview) | **GET** /v2/amicited/google-search-platform/overview | Get Gsc Overview |
| [**getGscPages()**](AmICitedGoogleSearchConsoleApi.md#getGscPages) | **GET** /v2/amicited/google-search-platform/pages | Get Gsc Pages |
| [**getGscQueries()**](AmICitedGoogleSearchConsoleApi.md#getGscQueries) | **GET** /v2/amicited/google-search-platform/queries | Get Gsc Queries |
| [**inspectGscUrl()**](AmICitedGoogleSearchConsoleApi.md#inspectGscUrl) | **POST** /v2/amicited/google-search-platform/url-inspection | Inspect Gsc Url |
| [**listGscSitemaps()**](AmICitedGoogleSearchConsoleApi.md#listGscSitemaps) | **GET** /v2/amicited/google-search-platform/sitemaps | List Gsc Sitemaps |
| [**requestGscIndexing()**](AmICitedGoogleSearchConsoleApi.md#requestGscIndexing) | **POST** /v2/amicited/google-search-platform/indexing | Request Gsc Indexing |
| [**requestGscIndexingBatch()**](AmICitedGoogleSearchConsoleApi.md#requestGscIndexingBatch) | **POST** /v2/amicited/google-search-platform/indexing/batch | Request Gsc Indexing Batch |
| [**setGscAutoIndexing()**](AmICitedGoogleSearchConsoleApi.md#setGscAutoIndexing) | **PATCH** /v2/amicited/google-search-platform/auto-indexing | Set Gsc Auto Indexing |
| [**submitGscSitemap()**](AmICitedGoogleSearchConsoleApi.md#submitGscSitemap) | **POST** /v2/amicited/google-search-platform/sitemaps | Submit Gsc Sitemap |
| [**validateGscUrlSchema()**](AmICitedGoogleSearchConsoleApi.md#validateGscUrlSchema) | **POST** /v2/amicited/google-search-platform/schema-validation | Validate Gsc Url Schema |


## `deleteGscSitemap()`

```php
deleteGscSitemap($gsc_sitemap_request): array<string,mixed>
```

Delete Gsc Sitemap

Delete a sitemap from the mapped GSC property.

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


$apiInstance = new FlowHunt\Api\AmICitedGoogleSearchConsoleApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$gsc_sitemap_request = new \FlowHunt\Model\GSCSitemapRequest(); // \FlowHunt\Model\GSCSitemapRequest

try {
    $result = $apiInstance->deleteGscSitemap($gsc_sitemap_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGoogleSearchConsoleApi->deleteGscSitemap: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **gsc_sitemap_request** | [**\FlowHunt\Model\GSCSitemapRequest**](../Model/GSCSitemapRequest.md)|  | |

### Return type

**array<string,mixed>**

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGscAdvancedReport()`

```php
getGscAdvancedReport($domain_id, $start_date, $end_date, $mode, $workspace_id, $countries, $devices): \FlowHunt\Model\GSCAdvancedReportResponse
```

Get Gsc Advanced Report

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


$apiInstance = new FlowHunt\Api\AmICitedGoogleSearchConsoleApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$mode = 'mode_example'; // string
$workspace_id = 'workspace_id_example'; // string
$countries = array('countries_example'); // string[]
$devices = array('devices_example'); // string[]

try {
    $result = $apiInstance->getGscAdvancedReport($domain_id, $start_date, $end_date, $mode, $workspace_id, $countries, $devices);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGoogleSearchConsoleApi->getGscAdvancedReport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **mode** | **string**|  | |
| **workspace_id** | **string**|  | |
| **countries** | [**string[]**](../Model/string.md)|  | [optional] |
| **devices** | [**string[]**](../Model/string.md)|  | [optional] |

### Return type

[**\FlowHunt\Model\GSCAdvancedReportResponse**](../Model/GSCAdvancedReportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGscCountries()`

```php
getGscCountries($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $surface, $group, $search, $page, $query, $country, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\GSCGroupedResponse
```

Get Gsc Countries

Return a filtered and sorted country-grain GSC report page.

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


$apiInstance = new FlowHunt\Api\AmICitedGoogleSearchConsoleApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$filter = array('filter_example'); // string[]
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$surface = new \FlowHunt\Model\\FlowHunt\Model\GSCSurface(); // \FlowHunt\Model\GSCSurface
$group = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchGroup(); // \FlowHunt\Model\OrganicSearchGroup
$search = 'search_example'; // string
$page = 'page_example'; // string
$query = 'query_example'; // string
$country = 'country_example'; // string
$directory = '/'; // string
$min_impressions = 0; // int
$position_min = 3.4; // float
$position_max = 3.4; // float
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchSort(); // \FlowHunt\Model\OrganicSearchSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getGscCountries($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $surface, $group, $search, $page, $query, $country, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGoogleSearchConsoleApi->getGscCountries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **surface** | [**\FlowHunt\Model\GSCSurface**](../Model/.md)|  | [optional] |
| **group** | [**\FlowHunt\Model\OrganicSearchGroup**](../Model/.md)|  | [optional] |
| **search** | **string**|  | [optional] |
| **page** | **string**|  | [optional] |
| **query** | **string**|  | [optional] |
| **country** | **string**|  | [optional] |
| **directory** | **string**|  | [optional] [default to &#39;/&#39;] |
| **min_impressions** | **int**|  | [optional] [default to 0] |
| **position_min** | **float**|  | [optional] |
| **position_max** | **float**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\OrganicSearchSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\GSCGroupedResponse**](../Model/GSCGroupedResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGscCountryInsights()`

```php
getGscCountryInsights($workspace_id, $domain_id, $start_date, $end_date): \FlowHunt\Model\GSCCountryInsightsResponse
```

Get Gsc Country Insights

Return market insights, the country × device matrix and shop orders.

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


$apiInstance = new FlowHunt\Api\AmICitedGoogleSearchConsoleApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime

try {
    $result = $apiInstance->getGscCountryInsights($workspace_id, $domain_id, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGoogleSearchConsoleApi->getGscCountryInsights: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |

### Return type

[**\FlowHunt\Model\GSCCountryInsightsResponse**](../Model/GSCCountryInsightsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGscDevices()`

```php
getGscDevices($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $surface, $group, $search, $page, $query, $country, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\GSCGroupedResponse
```

Get Gsc Devices

Return a filtered and sorted device-grain GSC report page.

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


$apiInstance = new FlowHunt\Api\AmICitedGoogleSearchConsoleApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$filter = array('filter_example'); // string[]
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$surface = new \FlowHunt\Model\\FlowHunt\Model\GSCSurface(); // \FlowHunt\Model\GSCSurface
$group = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchGroup(); // \FlowHunt\Model\OrganicSearchGroup
$search = 'search_example'; // string
$page = 'page_example'; // string
$query = 'query_example'; // string
$country = 'country_example'; // string
$directory = '/'; // string
$min_impressions = 0; // int
$position_min = 3.4; // float
$position_max = 3.4; // float
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchSort(); // \FlowHunt\Model\OrganicSearchSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getGscDevices($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $surface, $group, $search, $page, $query, $country, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGoogleSearchConsoleApi->getGscDevices: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **surface** | [**\FlowHunt\Model\GSCSurface**](../Model/.md)|  | [optional] |
| **group** | [**\FlowHunt\Model\OrganicSearchGroup**](../Model/.md)|  | [optional] |
| **search** | **string**|  | [optional] |
| **page** | **string**|  | [optional] |
| **query** | **string**|  | [optional] |
| **country** | **string**|  | [optional] |
| **directory** | **string**|  | [optional] [default to &#39;/&#39;] |
| **min_impressions** | **int**|  | [optional] [default to 0] |
| **position_min** | **float**|  | [optional] |
| **position_max** | **float**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\OrganicSearchSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\GSCGroupedResponse**](../Model/GSCGroupedResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGscDirectories()`

```php
getGscDirectories($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $surface, $group, $search, $page, $query, $country, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\GSCGroupedResponse
```

Get Gsc Directories

Return the immediate child directories of `directory`, with their totals.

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


$apiInstance = new FlowHunt\Api\AmICitedGoogleSearchConsoleApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$filter = array('filter_example'); // string[]
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$surface = new \FlowHunt\Model\\FlowHunt\Model\GSCSurface(); // \FlowHunt\Model\GSCSurface
$group = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchGroup(); // \FlowHunt\Model\OrganicSearchGroup
$search = 'search_example'; // string
$page = 'page_example'; // string
$query = 'query_example'; // string
$country = 'country_example'; // string
$directory = '/'; // string
$min_impressions = 0; // int
$position_min = 3.4; // float
$position_max = 3.4; // float
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchSort(); // \FlowHunt\Model\OrganicSearchSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getGscDirectories($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $surface, $group, $search, $page, $query, $country, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGoogleSearchConsoleApi->getGscDirectories: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **surface** | [**\FlowHunt\Model\GSCSurface**](../Model/.md)|  | [optional] |
| **group** | [**\FlowHunt\Model\OrganicSearchGroup**](../Model/.md)|  | [optional] |
| **search** | **string**|  | [optional] |
| **page** | **string**|  | [optional] |
| **query** | **string**|  | [optional] |
| **country** | **string**|  | [optional] |
| **directory** | **string**|  | [optional] [default to &#39;/&#39;] |
| **min_impressions** | **int**|  | [optional] [default to 0] |
| **position_min** | **float**|  | [optional] |
| **position_max** | **float**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\OrganicSearchSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\GSCGroupedResponse**](../Model/GSCGroupedResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGscHourlyInsight()`

```php
getGscHourlyInsight($domain_id, $start_date, $end_date, $report, $workspace_id, $countries, $devices, $timezone, $model, $window_hours): \FlowHunt\Model\ResponseGetGscHourlyInsight
```

Get Gsc Hourly Insight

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


$apiInstance = new FlowHunt\Api\AmICitedGoogleSearchConsoleApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$report = new \FlowHunt\Model\\FlowHunt\Model\GscHourlyInsight(); // \FlowHunt\Model\GscHourlyInsight
$workspace_id = 'workspace_id_example'; // string
$countries = array('countries_example'); // string[]
$devices = array('devices_example'); // string[]
$timezone = 'UTC'; // string
$model = 'last_touch'; // string
$window_hours = 24; // int

try {
    $result = $apiInstance->getGscHourlyInsight($domain_id, $start_date, $end_date, $report, $workspace_id, $countries, $devices, $timezone, $model, $window_hours);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGoogleSearchConsoleApi->getGscHourlyInsight: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **report** | [**\FlowHunt\Model\GscHourlyInsight**](../Model/.md)|  | |
| **workspace_id** | **string**|  | |
| **countries** | [**string[]**](../Model/string.md)|  | [optional] |
| **devices** | [**string[]**](../Model/string.md)|  | [optional] |
| **timezone** | **string**|  | [optional] [default to &#39;UTC&#39;] |
| **model** | **string**|  | [optional] [default to &#39;last_touch&#39;] |
| **window_hours** | **int**|  | [optional] [default to 24] |

### Return type

[**\FlowHunt\Model\ResponseGetGscHourlyInsight**](../Model/ResponseGetGscHourlyInsight.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGscIndexCoverage()`

```php
getGscIndexCoverage($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $surface, $group, $search, $page, $query, $country, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\GSCIndexCoverageResponse
```

Get Gsc Index Coverage

Return Google's index verdict for the property's busiest pages.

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


$apiInstance = new FlowHunt\Api\AmICitedGoogleSearchConsoleApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$filter = array('filter_example'); // string[]
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$surface = new \FlowHunt\Model\\FlowHunt\Model\GSCSurface(); // \FlowHunt\Model\GSCSurface
$group = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchGroup(); // \FlowHunt\Model\OrganicSearchGroup
$search = 'search_example'; // string
$page = 'page_example'; // string
$query = 'query_example'; // string
$country = 'country_example'; // string
$directory = '/'; // string
$min_impressions = 0; // int
$position_min = 3.4; // float
$position_max = 3.4; // float
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchSort(); // \FlowHunt\Model\OrganicSearchSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getGscIndexCoverage($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $surface, $group, $search, $page, $query, $country, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGoogleSearchConsoleApi->getGscIndexCoverage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **surface** | [**\FlowHunt\Model\GSCSurface**](../Model/.md)|  | [optional] |
| **group** | [**\FlowHunt\Model\OrganicSearchGroup**](../Model/.md)|  | [optional] |
| **search** | **string**|  | [optional] |
| **page** | **string**|  | [optional] |
| **query** | **string**|  | [optional] |
| **country** | **string**|  | [optional] |
| **directory** | **string**|  | [optional] [default to &#39;/&#39;] |
| **min_impressions** | **int**|  | [optional] [default to 0] |
| **position_min** | **float**|  | [optional] |
| **position_max** | **float**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\OrganicSearchSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\GSCIndexCoverageResponse**](../Model/GSCIndexCoverageResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGscOverview()`

```php
getGscOverview($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $surface, $group, $search, $page, $query, $country, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\GSCOverviewResponse
```

Get Gsc Overview

Return GSC totals and daily trends for current and comparison periods.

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


$apiInstance = new FlowHunt\Api\AmICitedGoogleSearchConsoleApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$filter = array('filter_example'); // string[]
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$surface = new \FlowHunt\Model\\FlowHunt\Model\GSCSurface(); // \FlowHunt\Model\GSCSurface
$group = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchGroup(); // \FlowHunt\Model\OrganicSearchGroup
$search = 'search_example'; // string
$page = 'page_example'; // string
$query = 'query_example'; // string
$country = 'country_example'; // string
$directory = '/'; // string
$min_impressions = 0; // int
$position_min = 3.4; // float
$position_max = 3.4; // float
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchSort(); // \FlowHunt\Model\OrganicSearchSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getGscOverview($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $surface, $group, $search, $page, $query, $country, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGoogleSearchConsoleApi->getGscOverview: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **surface** | [**\FlowHunt\Model\GSCSurface**](../Model/.md)|  | [optional] |
| **group** | [**\FlowHunt\Model\OrganicSearchGroup**](../Model/.md)|  | [optional] |
| **search** | **string**|  | [optional] |
| **page** | **string**|  | [optional] |
| **query** | **string**|  | [optional] |
| **country** | **string**|  | [optional] |
| **directory** | **string**|  | [optional] [default to &#39;/&#39;] |
| **min_impressions** | **int**|  | [optional] [default to 0] |
| **position_min** | **float**|  | [optional] |
| **position_max** | **float**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\OrganicSearchSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\GSCOverviewResponse**](../Model/GSCOverviewResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGscPages()`

```php
getGscPages($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $surface, $group, $search, $page, $query, $country, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\GSCGroupedResponse
```

Get Gsc Pages

Return a filtered and sorted page-grain GSC report page.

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


$apiInstance = new FlowHunt\Api\AmICitedGoogleSearchConsoleApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$filter = array('filter_example'); // string[]
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$surface = new \FlowHunt\Model\\FlowHunt\Model\GSCSurface(); // \FlowHunt\Model\GSCSurface
$group = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchGroup(); // \FlowHunt\Model\OrganicSearchGroup
$search = 'search_example'; // string
$page = 'page_example'; // string
$query = 'query_example'; // string
$country = 'country_example'; // string
$directory = '/'; // string
$min_impressions = 0; // int
$position_min = 3.4; // float
$position_max = 3.4; // float
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchSort(); // \FlowHunt\Model\OrganicSearchSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getGscPages($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $surface, $group, $search, $page, $query, $country, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGoogleSearchConsoleApi->getGscPages: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **surface** | [**\FlowHunt\Model\GSCSurface**](../Model/.md)|  | [optional] |
| **group** | [**\FlowHunt\Model\OrganicSearchGroup**](../Model/.md)|  | [optional] |
| **search** | **string**|  | [optional] |
| **page** | **string**|  | [optional] |
| **query** | **string**|  | [optional] |
| **country** | **string**|  | [optional] |
| **directory** | **string**|  | [optional] [default to &#39;/&#39;] |
| **min_impressions** | **int**|  | [optional] [default to 0] |
| **position_min** | **float**|  | [optional] |
| **position_max** | **float**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\OrganicSearchSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\GSCGroupedResponse**](../Model/GSCGroupedResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGscQueries()`

```php
getGscQueries($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $surface, $group, $search, $page, $query, $country, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\GSCGroupedResponse
```

Get Gsc Queries

Return a filtered and sorted query-grain GSC report page.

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


$apiInstance = new FlowHunt\Api\AmICitedGoogleSearchConsoleApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$filter = array('filter_example'); // string[]
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$surface = new \FlowHunt\Model\\FlowHunt\Model\GSCSurface(); // \FlowHunt\Model\GSCSurface
$group = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchGroup(); // \FlowHunt\Model\OrganicSearchGroup
$search = 'search_example'; // string
$page = 'page_example'; // string
$query = 'query_example'; // string
$country = 'country_example'; // string
$directory = '/'; // string
$min_impressions = 0; // int
$position_min = 3.4; // float
$position_max = 3.4; // float
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchSort(); // \FlowHunt\Model\OrganicSearchSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getGscQueries($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $surface, $group, $search, $page, $query, $country, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGoogleSearchConsoleApi->getGscQueries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **surface** | [**\FlowHunt\Model\GSCSurface**](../Model/.md)|  | [optional] |
| **group** | [**\FlowHunt\Model\OrganicSearchGroup**](../Model/.md)|  | [optional] |
| **search** | **string**|  | [optional] |
| **page** | **string**|  | [optional] |
| **query** | **string**|  | [optional] |
| **country** | **string**|  | [optional] |
| **directory** | **string**|  | [optional] [default to &#39;/&#39;] |
| **min_impressions** | **int**|  | [optional] [default to 0] |
| **position_min** | **float**|  | [optional] |
| **position_max** | **float**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\OrganicSearchSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\GSCGroupedResponse**](../Model/GSCGroupedResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `inspectGscUrl()`

```php
inspectGscUrl($gscurl_inspection_request): array<string,mixed>
```

Inspect Gsc Url

Inspect a URL live against the mapped GSC property.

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


$apiInstance = new FlowHunt\Api\AmICitedGoogleSearchConsoleApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$gscurl_inspection_request = new \FlowHunt\Model\GSCURLInspectionRequest(); // \FlowHunt\Model\GSCURLInspectionRequest

try {
    $result = $apiInstance->inspectGscUrl($gscurl_inspection_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGoogleSearchConsoleApi->inspectGscUrl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **gscurl_inspection_request** | [**\FlowHunt\Model\GSCURLInspectionRequest**](../Model/GSCURLInspectionRequest.md)|  | |

### Return type

**array<string,mixed>**

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listGscSitemaps()`

```php
listGscSitemaps($workspace_id, $domain_id): \FlowHunt\Model\GSCSitemapsResponse
```

List Gsc Sitemaps

List live sitemaps for the mapped GSC property.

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


$apiInstance = new FlowHunt\Api\AmICitedGoogleSearchConsoleApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string

try {
    $result = $apiInstance->listGscSitemaps($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGoogleSearchConsoleApi->listGscSitemaps: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\GSCSitemapsResponse**](../Model/GSCSitemapsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `requestGscIndexing()`

```php
requestGscIndexing($gsc_indexing_request): array<string,mixed>
```

Request Gsc Indexing

Submit one URL notification to Google's Indexing API.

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


$apiInstance = new FlowHunt\Api\AmICitedGoogleSearchConsoleApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$gsc_indexing_request = new \FlowHunt\Model\GSCIndexingRequest(); // \FlowHunt\Model\GSCIndexingRequest

try {
    $result = $apiInstance->requestGscIndexing($gsc_indexing_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGoogleSearchConsoleApi->requestGscIndexing: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **gsc_indexing_request** | [**\FlowHunt\Model\GSCIndexingRequest**](../Model/GSCIndexingRequest.md)|  | |

### Return type

**array<string,mixed>**

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `requestGscIndexingBatch()`

```php
requestGscIndexingBatch($gsc_batch_indexing_request): \FlowHunt\Model\GSCBatchIndexingResponse
```

Request Gsc Indexing Batch

Submit a bounded URL notification batch to Google's Indexing API.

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


$apiInstance = new FlowHunt\Api\AmICitedGoogleSearchConsoleApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$gsc_batch_indexing_request = new \FlowHunt\Model\GSCBatchIndexingRequest(); // \FlowHunt\Model\GSCBatchIndexingRequest

try {
    $result = $apiInstance->requestGscIndexingBatch($gsc_batch_indexing_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGoogleSearchConsoleApi->requestGscIndexingBatch: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **gsc_batch_indexing_request** | [**\FlowHunt\Model\GSCBatchIndexingRequest**](../Model/GSCBatchIndexingRequest.md)|  | |

### Return type

[**\FlowHunt\Model\GSCBatchIndexingResponse**](../Model/GSCBatchIndexingResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setGscAutoIndexing()`

```php
setGscAutoIndexing($gsc_set_auto_indexing_request): \FlowHunt\Model\AmICitedPlatformConnectionResponse
```

Set Gsc Auto Indexing

Toggle automatic indexing of the domain's new and changed URLs.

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


$apiInstance = new FlowHunt\Api\AmICitedGoogleSearchConsoleApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$gsc_set_auto_indexing_request = new \FlowHunt\Model\GSCSetAutoIndexingRequest(); // \FlowHunt\Model\GSCSetAutoIndexingRequest

try {
    $result = $apiInstance->setGscAutoIndexing($gsc_set_auto_indexing_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGoogleSearchConsoleApi->setGscAutoIndexing: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **gsc_set_auto_indexing_request** | [**\FlowHunt\Model\GSCSetAutoIndexingRequest**](../Model/GSCSetAutoIndexingRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedPlatformConnectionResponse**](../Model/AmICitedPlatformConnectionResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `submitGscSitemap()`

```php
submitGscSitemap($gsc_sitemap_request): array<string,mixed>
```

Submit Gsc Sitemap

Submit a sitemap to the mapped GSC property.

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


$apiInstance = new FlowHunt\Api\AmICitedGoogleSearchConsoleApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$gsc_sitemap_request = new \FlowHunt\Model\GSCSitemapRequest(); // \FlowHunt\Model\GSCSitemapRequest

try {
    $result = $apiInstance->submitGscSitemap($gsc_sitemap_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGoogleSearchConsoleApi->submitGscSitemap: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **gsc_sitemap_request** | [**\FlowHunt\Model\GSCSitemapRequest**](../Model/GSCSitemapRequest.md)|  | |

### Return type

**array<string,mixed>**

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `validateGscUrlSchema()`

```php
validateGscUrlSchema($gscurl_inspection_request): array<string,mixed>
```

Validate Gsc Url Schema

Read the structured data one URL of the mapped property publishes.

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


$apiInstance = new FlowHunt\Api\AmICitedGoogleSearchConsoleApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$gscurl_inspection_request = new \FlowHunt\Model\GSCURLInspectionRequest(); // \FlowHunt\Model\GSCURLInspectionRequest

try {
    $result = $apiInstance->validateGscUrlSchema($gscurl_inspection_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGoogleSearchConsoleApi->validateGscUrlSchema: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **gscurl_inspection_request** | [**\FlowHunt\Model\GSCURLInspectionRequest**](../Model/GSCURLInspectionRequest.md)|  | |

### Return type

**array<string,mixed>**

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
