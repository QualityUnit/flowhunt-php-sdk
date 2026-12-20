# FlowHunt\AmICitedBingWebmasterToolsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**generateIndexnowKey()**](AmICitedBingWebmasterToolsApi.md#generateIndexnowKey) | **POST** /v2/amicited/bing-webmaster-platform/indexnow/generate-key | Generate Indexnow Key |
| [**getBingWmtCrawlIssues()**](AmICitedBingWebmasterToolsApi.md#getBingWmtCrawlIssues) | **GET** /v2/amicited/bing-webmaster-platform/crawl/issues | Get Bing Wmt Crawl Issues |
| [**getBingWmtCrawlStats()**](AmICitedBingWebmasterToolsApi.md#getBingWmtCrawlStats) | **GET** /v2/amicited/bing-webmaster-platform/crawl/stats | Get Bing Wmt Crawl Stats |
| [**getBingWmtDirectories()**](AmICitedBingWebmasterToolsApi.md#getBingWmtDirectories) | **GET** /v2/amicited/bing-webmaster-platform/directories | Get Bing Wmt Directories |
| [**getBingWmtOverview()**](AmICitedBingWebmasterToolsApi.md#getBingWmtOverview) | **GET** /v2/amicited/bing-webmaster-platform/overview | Get Bing Wmt Overview |
| [**getBingWmtPages()**](AmICitedBingWebmasterToolsApi.md#getBingWmtPages) | **GET** /v2/amicited/bing-webmaster-platform/pages | Get Bing Wmt Pages |
| [**getBingWmtQueries()**](AmICitedBingWebmasterToolsApi.md#getBingWmtQueries) | **GET** /v2/amicited/bing-webmaster-platform/queries | Get Bing Wmt Queries |
| [**getBingWmtUrlSubmissionQuota()**](AmICitedBingWebmasterToolsApi.md#getBingWmtUrlSubmissionQuota) | **GET** /v2/amicited/bing-webmaster-platform/url-submission/quota | Get Bing Wmt Url Submission Quota |
| [**getIndexnowStatus()**](AmICitedBingWebmasterToolsApi.md#getIndexnowStatus) | **GET** /v2/amicited/bing-webmaster-platform/indexnow/ | Get Indexnow Status |
| [**setIndexnowAutoSubmit()**](AmICitedBingWebmasterToolsApi.md#setIndexnowAutoSubmit) | **PATCH** /v2/amicited/bing-webmaster-platform/indexnow/auto-submit | Set Indexnow Auto Submit |
| [**setIndexnowKey()**](AmICitedBingWebmasterToolsApi.md#setIndexnowKey) | **PUT** /v2/amicited/bing-webmaster-platform/indexnow/key | Set Indexnow Key |
| [**submitBingWmtUrl()**](AmICitedBingWebmasterToolsApi.md#submitBingWmtUrl) | **POST** /v2/amicited/bing-webmaster-platform/url-submission | Submit Bing Wmt Url |
| [**submitBingWmtUrlBatch()**](AmICitedBingWebmasterToolsApi.md#submitBingWmtUrlBatch) | **POST** /v2/amicited/bing-webmaster-platform/url-submission/batch | Submit Bing Wmt Url Batch |
| [**submitIndexnowUrls()**](AmICitedBingWebmasterToolsApi.md#submitIndexnowUrls) | **POST** /v2/amicited/bing-webmaster-platform/indexnow/submit | Submit Indexnow Urls |
| [**verifyIndexnowKeyFile()**](AmICitedBingWebmasterToolsApi.md#verifyIndexnowKeyFile) | **POST** /v2/amicited/bing-webmaster-platform/indexnow/verify-key-file | Verify Indexnow Key File |


## `generateIndexnowKey()`

```php
generateIndexnowKey($index_now_scoped_request): \FlowHunt\Model\IndexNowStatusResponse
```

Generate Indexnow Key

Generate and store a random encrypted key.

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


$apiInstance = new FlowHunt\Api\AmICitedBingWebmasterToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$index_now_scoped_request = new \FlowHunt\Model\IndexNowScopedRequest(); // \FlowHunt\Model\IndexNowScopedRequest

try {
    $result = $apiInstance->generateIndexnowKey($index_now_scoped_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBingWebmasterToolsApi->generateIndexnowKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **index_now_scoped_request** | [**\FlowHunt\Model\IndexNowScopedRequest**](../Model/IndexNowScopedRequest.md)|  | |

### Return type

[**\FlowHunt\Model\IndexNowStatusResponse**](../Model/IndexNowStatusResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBingWmtCrawlIssues()`

```php
getBingWmtCrawlIssues($workspace_id, $domain_id): \FlowHunt\Model\BingWMTCrawlIssuesResponse
```

Get Bing Wmt Crawl Issues

Return live crawl issues for the mapped Bing site.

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


$apiInstance = new FlowHunt\Api\AmICitedBingWebmasterToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string

try {
    $result = $apiInstance->getBingWmtCrawlIssues($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBingWebmasterToolsApi->getBingWmtCrawlIssues: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\BingWMTCrawlIssuesResponse**](../Model/BingWMTCrawlIssuesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBingWmtCrawlStats()`

```php
getBingWmtCrawlStats($workspace_id, $domain_id): \FlowHunt\Model\BingWMTCrawlStatsResponse
```

Get Bing Wmt Crawl Stats

Return live crawl statistics for the mapped Bing site.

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


$apiInstance = new FlowHunt\Api\AmICitedBingWebmasterToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string

try {
    $result = $apiInstance->getBingWmtCrawlStats($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBingWebmasterToolsApi->getBingWmtCrawlStats: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\BingWMTCrawlStatsResponse**](../Model/BingWMTCrawlStatsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBingWmtDirectories()`

```php
getBingWmtDirectories($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $group, $search, $page, $query, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\BingWMTGroupedResponse
```

Get Bing Wmt Directories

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


$apiInstance = new FlowHunt\Api\AmICitedBingWebmasterToolsApi(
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
$group = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchGroup(); // \FlowHunt\Model\OrganicSearchGroup
$search = 'search_example'; // string
$page = 'page_example'; // string
$query = 'query_example'; // string
$directory = '/'; // string
$min_impressions = 0; // int
$position_min = 3.4; // float
$position_max = 3.4; // float
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchSort(); // \FlowHunt\Model\OrganicSearchSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getBingWmtDirectories($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $group, $search, $page, $query, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBingWebmasterToolsApi->getBingWmtDirectories: ', $e->getMessage(), PHP_EOL;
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
| **group** | [**\FlowHunt\Model\OrganicSearchGroup**](../Model/.md)|  | [optional] |
| **search** | **string**|  | [optional] |
| **page** | **string**|  | [optional] |
| **query** | **string**|  | [optional] |
| **directory** | **string**|  | [optional] [default to &#39;/&#39;] |
| **min_impressions** | **int**|  | [optional] [default to 0] |
| **position_min** | **float**|  | [optional] |
| **position_max** | **float**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\OrganicSearchSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\BingWMTGroupedResponse**](../Model/BingWMTGroupedResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBingWmtOverview()`

```php
getBingWmtOverview($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $group, $search, $page, $query, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\BingWMTOverviewResponse
```

Get Bing Wmt Overview

Return Bing totals and trends for current and comparison periods.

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


$apiInstance = new FlowHunt\Api\AmICitedBingWebmasterToolsApi(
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
$group = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchGroup(); // \FlowHunt\Model\OrganicSearchGroup
$search = 'search_example'; // string
$page = 'page_example'; // string
$query = 'query_example'; // string
$directory = '/'; // string
$min_impressions = 0; // int
$position_min = 3.4; // float
$position_max = 3.4; // float
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchSort(); // \FlowHunt\Model\OrganicSearchSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getBingWmtOverview($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $group, $search, $page, $query, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBingWebmasterToolsApi->getBingWmtOverview: ', $e->getMessage(), PHP_EOL;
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
| **group** | [**\FlowHunt\Model\OrganicSearchGroup**](../Model/.md)|  | [optional] |
| **search** | **string**|  | [optional] |
| **page** | **string**|  | [optional] |
| **query** | **string**|  | [optional] |
| **directory** | **string**|  | [optional] [default to &#39;/&#39;] |
| **min_impressions** | **int**|  | [optional] [default to 0] |
| **position_min** | **float**|  | [optional] |
| **position_max** | **float**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\OrganicSearchSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\BingWMTOverviewResponse**](../Model/BingWMTOverviewResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBingWmtPages()`

```php
getBingWmtPages($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $group, $search, $page, $query, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\BingWMTGroupedResponse
```

Get Bing Wmt Pages

Return a filtered page-grain Bing report page.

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


$apiInstance = new FlowHunt\Api\AmICitedBingWebmasterToolsApi(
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
$group = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchGroup(); // \FlowHunt\Model\OrganicSearchGroup
$search = 'search_example'; // string
$page = 'page_example'; // string
$query = 'query_example'; // string
$directory = '/'; // string
$min_impressions = 0; // int
$position_min = 3.4; // float
$position_max = 3.4; // float
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchSort(); // \FlowHunt\Model\OrganicSearchSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getBingWmtPages($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $group, $search, $page, $query, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBingWebmasterToolsApi->getBingWmtPages: ', $e->getMessage(), PHP_EOL;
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
| **group** | [**\FlowHunt\Model\OrganicSearchGroup**](../Model/.md)|  | [optional] |
| **search** | **string**|  | [optional] |
| **page** | **string**|  | [optional] |
| **query** | **string**|  | [optional] |
| **directory** | **string**|  | [optional] [default to &#39;/&#39;] |
| **min_impressions** | **int**|  | [optional] [default to 0] |
| **position_min** | **float**|  | [optional] |
| **position_max** | **float**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\OrganicSearchSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\BingWMTGroupedResponse**](../Model/BingWMTGroupedResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBingWmtQueries()`

```php
getBingWmtQueries($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $group, $search, $page, $query, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\BingWMTGroupedResponse
```

Get Bing Wmt Queries

Return a filtered query-grain Bing report page.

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


$apiInstance = new FlowHunt\Api\AmICitedBingWebmasterToolsApi(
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
$group = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchGroup(); // \FlowHunt\Model\OrganicSearchGroup
$search = 'search_example'; // string
$page = 'page_example'; // string
$query = 'query_example'; // string
$directory = '/'; // string
$min_impressions = 0; // int
$position_min = 3.4; // float
$position_max = 3.4; // float
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\OrganicSearchSort(); // \FlowHunt\Model\OrganicSearchSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getBingWmtQueries($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $group, $search, $page, $query, $directory, $min_impressions, $position_min, $position_max, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBingWebmasterToolsApi->getBingWmtQueries: ', $e->getMessage(), PHP_EOL;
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
| **group** | [**\FlowHunt\Model\OrganicSearchGroup**](../Model/.md)|  | [optional] |
| **search** | **string**|  | [optional] |
| **page** | **string**|  | [optional] |
| **query** | **string**|  | [optional] |
| **directory** | **string**|  | [optional] [default to &#39;/&#39;] |
| **min_impressions** | **int**|  | [optional] [default to 0] |
| **position_min** | **float**|  | [optional] |
| **position_max** | **float**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\OrganicSearchSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\BingWMTGroupedResponse**](../Model/BingWMTGroupedResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBingWmtUrlSubmissionQuota()`

```php
getBingWmtUrlSubmissionQuota($workspace_id, $domain_id): \FlowHunt\Model\BingWMTURLSubmissionQuotaResponse
```

Get Bing Wmt Url Submission Quota

Return live URL submission quota for the mapped Bing site.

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


$apiInstance = new FlowHunt\Api\AmICitedBingWebmasterToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string

try {
    $result = $apiInstance->getBingWmtUrlSubmissionQuota($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBingWebmasterToolsApi->getBingWmtUrlSubmissionQuota: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\BingWMTURLSubmissionQuotaResponse**](../Model/BingWMTURLSubmissionQuotaResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getIndexnowStatus()`

```php
getIndexnowStatus($workspace_id, $domain_id): \FlowHunt\Model\IndexNowStatusResponse
```

Get Indexnow Status

Return stored-key and verification-file setup state.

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


$apiInstance = new FlowHunt\Api\AmICitedBingWebmasterToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string

try {
    $result = $apiInstance->getIndexnowStatus($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBingWebmasterToolsApi->getIndexnowStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\IndexNowStatusResponse**](../Model/IndexNowStatusResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setIndexnowAutoSubmit()`

```php
setIndexnowAutoSubmit($index_now_set_auto_submit_request): \FlowHunt\Model\IndexNowStatusResponse
```

Set Indexnow Auto Submit

Toggle added-URL automatic submission.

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


$apiInstance = new FlowHunt\Api\AmICitedBingWebmasterToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$index_now_set_auto_submit_request = new \FlowHunt\Model\IndexNowSetAutoSubmitRequest(); // \FlowHunt\Model\IndexNowSetAutoSubmitRequest

try {
    $result = $apiInstance->setIndexnowAutoSubmit($index_now_set_auto_submit_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBingWebmasterToolsApi->setIndexnowAutoSubmit: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **index_now_set_auto_submit_request** | [**\FlowHunt\Model\IndexNowSetAutoSubmitRequest**](../Model/IndexNowSetAutoSubmitRequest.md)|  | |

### Return type

[**\FlowHunt\Model\IndexNowStatusResponse**](../Model/IndexNowStatusResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setIndexnowKey()`

```php
setIndexnowKey($index_now_set_key_request): \FlowHunt\Model\IndexNowStatusResponse
```

Set Indexnow Key

Validate and store a caller-provided key.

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


$apiInstance = new FlowHunt\Api\AmICitedBingWebmasterToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$index_now_set_key_request = new \FlowHunt\Model\IndexNowSetKeyRequest(); // \FlowHunt\Model\IndexNowSetKeyRequest

try {
    $result = $apiInstance->setIndexnowKey($index_now_set_key_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBingWebmasterToolsApi->setIndexnowKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **index_now_set_key_request** | [**\FlowHunt\Model\IndexNowSetKeyRequest**](../Model/IndexNowSetKeyRequest.md)|  | |

### Return type

[**\FlowHunt\Model\IndexNowStatusResponse**](../Model/IndexNowStatusResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `submitBingWmtUrl()`

```php
submitBingWmtUrl($bing_wmturl_submission_request): \FlowHunt\Model\BingWMTURLSubmissionResponse
```

Submit Bing Wmt Url

Submit one URL to the mapped Bing site.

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


$apiInstance = new FlowHunt\Api\AmICitedBingWebmasterToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$bing_wmturl_submission_request = new \FlowHunt\Model\BingWMTURLSubmissionRequest(); // \FlowHunt\Model\BingWMTURLSubmissionRequest

try {
    $result = $apiInstance->submitBingWmtUrl($bing_wmturl_submission_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBingWebmasterToolsApi->submitBingWmtUrl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **bing_wmturl_submission_request** | [**\FlowHunt\Model\BingWMTURLSubmissionRequest**](../Model/BingWMTURLSubmissionRequest.md)|  | |

### Return type

[**\FlowHunt\Model\BingWMTURLSubmissionResponse**](../Model/BingWMTURLSubmissionResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `submitBingWmtUrlBatch()`

```php
submitBingWmtUrlBatch($bing_wmt_batch_url_submission_request): \FlowHunt\Model\BingWMTURLSubmissionResponse
```

Submit Bing Wmt Url Batch

Submit one URL batch to the mapped Bing site.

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


$apiInstance = new FlowHunt\Api\AmICitedBingWebmasterToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$bing_wmt_batch_url_submission_request = new \FlowHunt\Model\BingWMTBatchURLSubmissionRequest(); // \FlowHunt\Model\BingWMTBatchURLSubmissionRequest

try {
    $result = $apiInstance->submitBingWmtUrlBatch($bing_wmt_batch_url_submission_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBingWebmasterToolsApi->submitBingWmtUrlBatch: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **bing_wmt_batch_url_submission_request** | [**\FlowHunt\Model\BingWMTBatchURLSubmissionRequest**](../Model/BingWMTBatchURLSubmissionRequest.md)|  | |

### Return type

[**\FlowHunt\Model\BingWMTURLSubmissionResponse**](../Model/BingWMTURLSubmissionResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `submitIndexnowUrls()`

```php
submitIndexnowUrls($index_now_submit_request): \FlowHunt\Model\IndexNowSubmitResponse
```

Submit Indexnow Urls

Submit one bounded domain-owned URL batch.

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


$apiInstance = new FlowHunt\Api\AmICitedBingWebmasterToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$index_now_submit_request = new \FlowHunt\Model\IndexNowSubmitRequest(); // \FlowHunt\Model\IndexNowSubmitRequest

try {
    $result = $apiInstance->submitIndexnowUrls($index_now_submit_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBingWebmasterToolsApi->submitIndexnowUrls: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **index_now_submit_request** | [**\FlowHunt\Model\IndexNowSubmitRequest**](../Model/IndexNowSubmitRequest.md)|  | |

### Return type

[**\FlowHunt\Model\IndexNowSubmitResponse**](../Model/IndexNowSubmitResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `verifyIndexnowKeyFile()`

```php
verifyIndexnowKeyFile($index_now_scoped_request): \FlowHunt\Model\IndexNowKeyFileResponse
```

Verify Indexnow Key File

Re-read the domain's key file and report whether it proves ownership.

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


$apiInstance = new FlowHunt\Api\AmICitedBingWebmasterToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$index_now_scoped_request = new \FlowHunt\Model\IndexNowScopedRequest(); // \FlowHunt\Model\IndexNowScopedRequest

try {
    $result = $apiInstance->verifyIndexnowKeyFile($index_now_scoped_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBingWebmasterToolsApi->verifyIndexnowKeyFile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **index_now_scoped_request** | [**\FlowHunt\Model\IndexNowScopedRequest**](../Model/IndexNowScopedRequest.md)|  | |

### Return type

[**\FlowHunt\Model\IndexNowKeyFileResponse**](../Model/IndexNowKeyFileResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
