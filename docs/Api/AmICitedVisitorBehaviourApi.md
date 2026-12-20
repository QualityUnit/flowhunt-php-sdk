# FlowHunt\AmICitedVisitorBehaviourApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getClarityOverview()**](AmICitedVisitorBehaviourApi.md#getClarityOverview) | **GET** /v2/amicited/ux-analytics/overview | Get Clarity Overview |
| [**getClarityPageTrend()**](AmICitedVisitorBehaviourApi.md#getClarityPageTrend) | **GET** /v2/amicited/ux-analytics/page-trend | Get Clarity Page Trend |
| [**getClarityPages()**](AmICitedVisitorBehaviourApi.md#getClarityPages) | **GET** /v2/amicited/ux-analytics/pages | Get Clarity Pages |


## `getClarityOverview()`

```php
getClarityOverview($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date): \FlowHunt\Model\AmICitedClarityOverviewResponse
```

Get Clarity Overview

Return site behaviour against the previous period, by channel and AI source.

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


$apiInstance = new FlowHunt\Api\AmICitedVisitorBehaviourApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive

try {
    $result = $apiInstance->getClarityOverview($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedVisitorBehaviourApi->getClarityOverview: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedClarityOverviewResponse**](../Model/AmICitedClarityOverviewResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getClarityPageTrend()`

```php
getClarityPageTrend($start_date, $end_date, $workspace_id, $domain_id, $url, $comparison_start_date, $comparison_end_date): \FlowHunt\Model\AmICitedClarityPageTrendResponse
```

Get Clarity Page Trend

Return one page's daily sessions, AI sessions, friction and reading.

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


$apiInstance = new FlowHunt\Api\AmICitedVisitorBehaviourApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$url = 'url_example'; // string | A page URL exactly as the page list returns it
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive

try {
    $result = $apiInstance->getClarityPageTrend($start_date, $end_date, $workspace_id, $domain_id, $url, $comparison_start_date, $comparison_end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedVisitorBehaviourApi->getClarityPageTrend: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **url** | **string**| A page URL exactly as the page list returns it | |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedClarityPageTrendResponse**](../Model/AmICitedClarityPageTrendResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getClarityPages()`

```php
getClarityPages($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date, $sort, $issue, $search, $limit, $offset): \FlowHunt\Model\AmICitedClarityPagesResponse
```

Get Clarity Pages

Return pages ranked by the visitors their problems cost, with issues.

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


$apiInstance = new FlowHunt\Api\AmICitedVisitorBehaviourApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$sort = 'priority'; // string | priority ranks by visitors who hit a frustration signal, counting search and AI visitors twice; scroll_depth puts the least-read pages first; the others order largest first
$issue = 'issue_example'; // string | Only pages flagged with this issue
$search = 'search_example'; // string | Only URLs containing this text
$limit = 50; // int | Pages per page
$offset = 0; // int | Pages to skip

try {
    $result = $apiInstance->getClarityPages($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date, $sort, $issue, $search, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedVisitorBehaviourApi->getClarityPages: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **sort** | **string**| priority ranks by visitors who hit a frustration signal, counting search and AI visitors twice; scroll_depth puts the least-read pages first; the others order largest first | [optional] [default to &#39;priority&#39;] |
| **issue** | **string**| Only pages flagged with this issue | [optional] |
| **search** | **string**| Only URLs containing this text | [optional] |
| **limit** | **int**| Pages per page | [optional] [default to 50] |
| **offset** | **int**| Pages to skip | [optional] [default to 0] |

### Return type

[**\FlowHunt\Model\AmICitedClarityPagesResponse**](../Model/AmICitedClarityPagesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
