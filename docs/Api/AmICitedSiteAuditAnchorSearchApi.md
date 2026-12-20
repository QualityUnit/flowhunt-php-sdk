# FlowHunt\AmICitedSiteAuditAnchorSearchApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAnchorSearchAnalysis()**](AmICitedSiteAuditAnchorSearchApi.md#getAnchorSearchAnalysis) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-search-analyses/{analysis_id} | Get Anchor Search Analysis |
| [**getSiteAuditAnchorSearchReport()**](AmICitedSiteAuditAnchorSearchApi.md#getSiteAuditAnchorSearchReport) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-search-report | Get Site Audit Anchor Search Report |
| [**startAnchorSearchAnalysis()**](AmICitedSiteAuditAnchorSearchApi.md#startAnchorSearchAnalysis) | **POST** /v2/amicited/domains/{domain_id}/site-audit/anchor-search-analyses | Start Anchor Search Analysis |


## `getAnchorSearchAnalysis()`

```php
getAnchorSearchAnalysis($domain_id, $analysis_id, $workspace_id, $scope, $match_mode, $sort, $sort_order, $page, $page_size): \FlowHunt\Model\AnchorSearchAnalysisResponse
```

Get Anchor Search Analysis

Poll or page one tenant-bound analysis without rescanning source marts.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditAnchorSearchApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$analysis_id = 'analysis_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$scope = new \FlowHunt\Model\\FlowHunt\Model\AnchorSearchScope(); // \FlowHunt\Model\AnchorSearchScope
$match_mode = new \FlowHunt\Model\\FlowHunt\Model\AnchorSearchMatchMode(); // \FlowHunt\Model\AnchorSearchMatchMode
$sort = new \FlowHunt\Model\\FlowHunt\Model\AnchorSearchSort(); // \FlowHunt\Model\AnchorSearchSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedAnchorSearchModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedAnchorSearchModelsSortOrder
$page = 1; // int
$page_size = 25; // int

try {
    $result = $apiInstance->getAnchorSearchAnalysis($domain_id, $analysis_id, $workspace_id, $scope, $match_mode, $sort, $sort_order, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditAnchorSearchApi->getAnchorSearchAnalysis: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **analysis_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **scope** | [**\FlowHunt\Model\AnchorSearchScope**](../Model/.md)|  | [optional] |
| **match_mode** | [**\FlowHunt\Model\AnchorSearchMatchMode**](../Model/.md)|  | [optional] |
| **sort** | [**\FlowHunt\Model\AnchorSearchSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedAnchorSearchModelsSortOrder**](../Model/.md)|  | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **page_size** | **int**|  | [optional] [default to 25] |

### Return type

[**\FlowHunt\Model\AnchorSearchAnalysisResponse**](../Model/AnchorSearchAnalysisResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteAuditAnchorSearchReport()`

```php
getSiteAuditAnchorSearchReport($domain_id, $workspace_id, $scope, $match_mode, $sort, $sort_order, $page, $page_size): \FlowHunt\Model\AnchorSearchAnalysisResponse
```

Get Site Audit Anchor Search Report

Read the automatic report or coalesce one stable legacy backfill.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditAnchorSearchApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$scope = new \FlowHunt\Model\\FlowHunt\Model\AnchorSearchScope(); // \FlowHunt\Model\AnchorSearchScope
$match_mode = new \FlowHunt\Model\\FlowHunt\Model\AnchorSearchMatchMode(); // \FlowHunt\Model\AnchorSearchMatchMode
$sort = new \FlowHunt\Model\\FlowHunt\Model\AnchorSearchSort(); // \FlowHunt\Model\AnchorSearchSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedAnchorSearchModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedAnchorSearchModelsSortOrder
$page = 1; // int
$page_size = 25; // int

try {
    $result = $apiInstance->getSiteAuditAnchorSearchReport($domain_id, $workspace_id, $scope, $match_mode, $sort, $sort_order, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditAnchorSearchApi->getSiteAuditAnchorSearchReport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **scope** | [**\FlowHunt\Model\AnchorSearchScope**](../Model/.md)|  | [optional] |
| **match_mode** | [**\FlowHunt\Model\AnchorSearchMatchMode**](../Model/.md)|  | [optional] |
| **sort** | [**\FlowHunt\Model\AnchorSearchSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedAnchorSearchModelsSortOrder**](../Model/.md)|  | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **page_size** | **int**|  | [optional] [default to 25] |

### Return type

[**\FlowHunt\Model\AnchorSearchAnalysisResponse**](../Model/AnchorSearchAnalysisResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `startAnchorSearchAnalysis()`

```php
startAnchorSearchAnalysis($domain_id, $anchor_search_analysis_request): \FlowHunt\Model\AnchorSearchAnalysisResponse
```

Start Anchor Search Analysis

Build both scopes and matching modes from one immutable graph snapshot.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditAnchorSearchApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$anchor_search_analysis_request = new \FlowHunt\Model\AnchorSearchAnalysisRequest(); // \FlowHunt\Model\AnchorSearchAnalysisRequest

try {
    $result = $apiInstance->startAnchorSearchAnalysis($domain_id, $anchor_search_analysis_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditAnchorSearchApi->startAnchorSearchAnalysis: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **anchor_search_analysis_request** | [**\FlowHunt\Model\AnchorSearchAnalysisRequest**](../Model/AnchorSearchAnalysisRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AnchorSearchAnalysisResponse**](../Model/AnchorSearchAnalysisResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
