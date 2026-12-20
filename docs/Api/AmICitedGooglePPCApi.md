# FlowHunt\AmICitedGooglePPCApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getGooglePpcCampaigns()**](AmICitedGooglePPCApi.md#getGooglePpcCampaigns) | **GET** /v2/amicited/google-ppc-platform/campaigns | Get Google Ppc Campaigns |
| [**getGooglePpcCountries()**](AmICitedGooglePPCApi.md#getGooglePpcCountries) | **GET** /v2/amicited/google-ppc-platform/countries | Get Google Ppc Countries |
| [**getGooglePpcDevices()**](AmICitedGooglePPCApi.md#getGooglePpcDevices) | **GET** /v2/amicited/google-ppc-platform/devices | Get Google Ppc Devices |
| [**getGooglePpcKeywordGraph()**](AmICitedGooglePPCApi.md#getGooglePpcKeywordGraph) | **GET** /v2/amicited/google-ppc-platform/keyword-graph | Get Google Ppc Keyword Graph |
| [**getGooglePpcKeywords()**](AmICitedGooglePPCApi.md#getGooglePpcKeywords) | **GET** /v2/amicited/google-ppc-platform/keywords | Get Google Ppc Keywords |
| [**getGooglePpcOverview()**](AmICitedGooglePPCApi.md#getGooglePpcOverview) | **GET** /v2/amicited/google-ppc-platform/overview | Get Google Ppc Overview |
| [**getGooglePpcSearchTerms()**](AmICitedGooglePPCApi.md#getGooglePpcSearchTerms) | **GET** /v2/amicited/google-ppc-platform/search-terms | Get Google Ppc Search Terms |


## `getGooglePpcCampaigns()`

```php
getGooglePpcCampaigns($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date): \FlowHunt\Model\GooglePPCCampaignsResponse
```

Get Google Ppc Campaigns

Return read-only campaign and ad-group rollups.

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


$apiInstance = new FlowHunt\Api\AmICitedGooglePPCApi(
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

try {
    $result = $apiInstance->getGooglePpcCampaigns($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGooglePPCApi->getGooglePpcCampaigns: ', $e->getMessage(), PHP_EOL;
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

### Return type

[**\FlowHunt\Model\GooglePPCCampaignsResponse**](../Model/GooglePPCCampaignsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGooglePpcCountries()`

```php
getGooglePpcCountries($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $campaign_id, $ad_group_id, $status, $min_spend_micros, $search, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\GooglePPCBreakdownPageResponse
```

Get Google Ppc Countries

Return paid metrics rolled up by country.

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


$apiInstance = new FlowHunt\Api\AmICitedGooglePPCApi(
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
$campaign_id = 'campaign_id_example'; // string
$ad_group_id = 'ad_group_id_example'; // string
$status = 'status_example'; // string
$min_spend_micros = 0; // int
$search = 'search_example'; // string
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\PaidBreakdownSort(); // \FlowHunt\Model\PaidBreakdownSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getGooglePpcCountries($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $campaign_id, $ad_group_id, $status, $min_spend_micros, $search, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGooglePPCApi->getGooglePpcCountries: ', $e->getMessage(), PHP_EOL;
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
| **campaign_id** | **string**|  | [optional] |
| **ad_group_id** | **string**|  | [optional] |
| **status** | **string**|  | [optional] |
| **min_spend_micros** | **int**|  | [optional] [default to 0] |
| **search** | **string**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\PaidBreakdownSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\GooglePPCBreakdownPageResponse**](../Model/GooglePPCBreakdownPageResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGooglePpcDevices()`

```php
getGooglePpcDevices($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $campaign_id, $ad_group_id, $status, $min_spend_micros, $search, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\GooglePPCBreakdownPageResponse
```

Get Google Ppc Devices

Return paid metrics rolled up by device.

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


$apiInstance = new FlowHunt\Api\AmICitedGooglePPCApi(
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
$campaign_id = 'campaign_id_example'; // string
$ad_group_id = 'ad_group_id_example'; // string
$status = 'status_example'; // string
$min_spend_micros = 0; // int
$search = 'search_example'; // string
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\PaidBreakdownSort(); // \FlowHunt\Model\PaidBreakdownSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getGooglePpcDevices($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $campaign_id, $ad_group_id, $status, $min_spend_micros, $search, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGooglePPCApi->getGooglePpcDevices: ', $e->getMessage(), PHP_EOL;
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
| **campaign_id** | **string**|  | [optional] |
| **ad_group_id** | **string**|  | [optional] |
| **status** | **string**|  | [optional] |
| **min_spend_micros** | **int**|  | [optional] [default to 0] |
| **search** | **string**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\PaidBreakdownSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\GooglePPCBreakdownPageResponse**](../Model/GooglePPCBreakdownPageResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGooglePpcKeywordGraph()`

```php
getGooglePpcKeywordGraph($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $campaign_id, $ad_group_id): \FlowHunt\Model\GooglePPCKeywordGraphResponse
```

Get Google Ppc Keyword Graph

Return keywords and the search terms they matched, as a graph.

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


$apiInstance = new FlowHunt\Api\AmICitedGooglePPCApi(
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
$campaign_id = 'campaign_id_example'; // string
$ad_group_id = 'ad_group_id_example'; // string

try {
    $result = $apiInstance->getGooglePpcKeywordGraph($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $campaign_id, $ad_group_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGooglePPCApi->getGooglePpcKeywordGraph: ', $e->getMessage(), PHP_EOL;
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
| **campaign_id** | **string**|  | [optional] |
| **ad_group_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\GooglePPCKeywordGraphResponse**](../Model/GooglePPCKeywordGraphResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGooglePpcKeywords()`

```php
getGooglePpcKeywords($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $campaign_id, $ad_group_id, $status, $min_spend_micros, $search, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\GooglePPCKeywordPageResponse
```

Get Google Ppc Keywords

Return a server-filtered and sorted paid-keyword page.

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


$apiInstance = new FlowHunt\Api\AmICitedGooglePPCApi(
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
$campaign_id = 'campaign_id_example'; // string
$ad_group_id = 'ad_group_id_example'; // string
$status = 'status_example'; // string
$min_spend_micros = 0; // int
$search = 'search_example'; // string
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\PaidKeywordSort(); // \FlowHunt\Model\PaidKeywordSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getGooglePpcKeywords($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $campaign_id, $ad_group_id, $status, $min_spend_micros, $search, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGooglePPCApi->getGooglePpcKeywords: ', $e->getMessage(), PHP_EOL;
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
| **campaign_id** | **string**|  | [optional] |
| **ad_group_id** | **string**|  | [optional] |
| **status** | **string**|  | [optional] |
| **min_spend_micros** | **int**|  | [optional] [default to 0] |
| **search** | **string**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\PaidKeywordSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\GooglePPCKeywordPageResponse**](../Model/GooglePPCKeywordPageResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGooglePpcOverview()`

```php
getGooglePpcOverview($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date): \FlowHunt\Model\GooglePPCOverviewResponse
```

Get Google Ppc Overview

Return Google PPC totals and daily trends.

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


$apiInstance = new FlowHunt\Api\AmICitedGooglePPCApi(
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

try {
    $result = $apiInstance->getGooglePpcOverview($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGooglePPCApi->getGooglePpcOverview: ', $e->getMessage(), PHP_EOL;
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

### Return type

[**\FlowHunt\Model\GooglePPCOverviewResponse**](../Model/GooglePPCOverviewResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGooglePpcSearchTerms()`

```php
getGooglePpcSearchTerms($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $search, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\GooglePPCSearchTermPageResponse
```

Get Google Ppc Search Terms

Return a server-filtered and sorted paid search-term page.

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


$apiInstance = new FlowHunt\Api\AmICitedGooglePPCApi(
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
$search = 'search_example'; // string
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\PaidSearchTermSort(); // \FlowHunt\Model\PaidSearchTermSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getGooglePpcSearchTerms($workspace_id, $domain_id, $start_date, $end_date, $filter, $comparison_start_date, $comparison_end_date, $search, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGooglePPCApi->getGooglePpcSearchTerms: ', $e->getMessage(), PHP_EOL;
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
| **search** | **string**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\PaidSearchTermSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\GooglePPCSearchTermPageResponse**](../Model/GooglePPCSearchTermPageResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
