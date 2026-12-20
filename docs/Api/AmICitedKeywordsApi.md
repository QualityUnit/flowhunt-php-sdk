# FlowHunt\AmICitedKeywordsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**aiKeywordSearchVolume()**](AmICitedKeywordsApi.md#aiKeywordSearchVolume) | **POST** /v2/amicited/keywords/ai-search-volume | Ai Keyword Search Volume |
| [**getAiKeywordSearchVolume()**](AmICitedKeywordsApi.md#getAiKeywordSearchVolume) | **GET** /v2/amicited/keywords/ai-search-volume/{request_id} | Get Ai Keyword Search Volume |
| [**getUnifiedKeywords()**](AmICitedKeywordsApi.md#getUnifiedKeywords) | **GET** /v2/amicited/keywords/unified | Get Unified Keywords |
| [**rankedKeywordsForUrl()**](AmICitedKeywordsApi.md#rankedKeywordsForUrl) | **POST** /v2/amicited/keywords/ranked-for-url | Ranked Keywords For Url |


## `aiKeywordSearchVolume()`

```php
aiKeywordSearchVolume($workspace_id, $am_i_cited_ai_keyword_volume_request): \FlowHunt\Model\AmICitedAiKeywordVolumesResponse
```

Ai Keyword Search Volume

Queue up to 1,000 AI keyword-demand phrases and return a request ID.  Globally deduplicated batches flush at 1,000 distinct phrases or after one hour. Cache hits are free; live work uses the workspace owner's current quota or credit pricing when vendor spend begins. Poll the returned ID.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_ai_keyword_volume_request = new \FlowHunt\Model\AmICitedAiKeywordVolumeRequest(); // \FlowHunt\Model\AmICitedAiKeywordVolumeRequest

try {
    $result = $apiInstance->aiKeywordSearchVolume($workspace_id, $am_i_cited_ai_keyword_volume_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordsApi->aiKeywordSearchVolume: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **am_i_cited_ai_keyword_volume_request** | [**\FlowHunt\Model\AmICitedAiKeywordVolumeRequest**](../Model/AmICitedAiKeywordVolumeRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedAiKeywordVolumesResponse**](../Model/AmICitedAiKeywordVolumesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAiKeywordSearchVolume()`

```php
getAiKeywordSearchVolume($request_id, $workspace_id): \FlowHunt\Model\AmICitedAiKeywordVolumesResponse
```

Get Ai Keyword Search Volume

Poll a queued AI keyword-volume request owned by this workspace.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$request_id = 'request_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getAiKeywordSearchVolume($request_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordsApi->getAiKeywordSearchVolume: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **request_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\AmICitedAiKeywordVolumesResponse**](../Model/AmICitedAiKeywordVolumesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getUnifiedKeywords()`

```php
getUnifiedKeywords($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $brand_segment, $sort_by, $sort_order, $offset, $limit, $organic_window, $organic_comparison_window): \FlowHunt\Model\AmICitedUnifiedKeywordsResponse
```

Get Unified Keywords

Return one page of the unified cross-channel keyword table.  One row per (keyword, country, device) carrying every connected platform's organic, paid and search-term metrics side by side, so a cross-channel report is a filter rather than a three-way join.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$filter = array('filter_example'); // string[]
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$brand_segment = new \FlowHunt\Model\\FlowHunt\Model\BrandSegment(); // \FlowHunt\Model\BrandSegment
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\DemandKeywordSort(); // \FlowHunt\Model\DemandKeywordSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int
$organic_window = array('organic_window_example'); // string[]
$organic_comparison_window = array('organic_comparison_window_example'); // string[]

try {
    $result = $apiInstance->getUnifiedKeywords($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $brand_segment, $sort_by, $sort_order, $offset, $limit, $organic_window, $organic_comparison_window);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordsApi->getUnifiedKeywords: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **brand_segment** | [**\FlowHunt\Model\BrandSegment**](../Model/.md)|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\DemandKeywordSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |
| **organic_window** | [**string[]**](../Model/string.md)|  | [optional] |
| **organic_comparison_window** | [**string[]**](../Model/string.md)|  | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedUnifiedKeywordsResponse**](../Model/AmICitedUnifiedKeywordsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `rankedKeywordsForUrl()`

```php
rankedKeywordsForUrl($workspace_id, $am_i_cited_ranked_keywords_request): \FlowHunt\Model\AmICitedRankedKeywordsResponse
```

Ranked Keywords For Url

Return the top keywords a URL's domain ranks for in Google organic.  Cache-first (shared across tenants) and best-effort credit-charged on a live lookup. On any DataForSEO failure returns 502 so the client can fall back to adding the competitor / entering prompts manually.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_ranked_keywords_request = new \FlowHunt\Model\AmICitedRankedKeywordsRequest(); // \FlowHunt\Model\AmICitedRankedKeywordsRequest

try {
    $result = $apiInstance->rankedKeywordsForUrl($workspace_id, $am_i_cited_ranked_keywords_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordsApi->rankedKeywordsForUrl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **am_i_cited_ranked_keywords_request** | [**\FlowHunt\Model\AmICitedRankedKeywordsRequest**](../Model/AmICitedRankedKeywordsRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedRankedKeywordsResponse**](../Model/AmICitedRankedKeywordsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
