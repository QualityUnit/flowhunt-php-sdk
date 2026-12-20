# FlowHunt\AmICitedReportsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAuthority()**](AmICitedReportsApi.md#getAuthority) | **GET** /v2/amicited/reports/authority | Get Authority |
| [**getAuthorityCorrelation()**](AmICitedReportsApi.md#getAuthorityCorrelation) | **GET** /v2/amicited/reports/authority-correlation | Get Authority Correlation |
| [**getAuthorityPositions()**](AmICitedReportsApi.md#getAuthorityPositions) | **GET** /v2/amicited/reports/authority-correlation/positions | Get Authority Positions |
| [**getCannibalizationQueries()**](AmICitedReportsApi.md#getCannibalizationQueries) | **GET** /v2/amicited/reports/cannibalization/queries | Get Cannibalization Queries |
| [**getCannibalizationQuery()**](AmICitedReportsApi.md#getCannibalizationQuery) | **GET** /v2/amicited/reports/cannibalization/query | Get Cannibalization Query |
| [**getCannibalizationTrend()**](AmICitedReportsApi.md#getCannibalizationTrend) | **GET** /v2/amicited/reports/cannibalization/trend | Get Cannibalization Trend |
| [**getCompetitorSitemapStructure()**](AmICitedReportsApi.md#getCompetitorSitemapStructure) | **GET** /v2/amicited/reports/competitor-sitemaps/structure | Get Competitor Sitemap Structure |
| [**getCompetitorSitemapVelocity()**](AmICitedReportsApi.md#getCompetitorSitemapVelocity) | **GET** /v2/amicited/reports/competitor-sitemaps/velocity | Get Competitor Sitemap Velocity |
| [**getCompetitorSitemapVocabulary()**](AmICitedReportsApi.md#getCompetitorSitemapVocabulary) | **GET** /v2/amicited/reports/competitor-sitemaps/vocabulary | Get Competitor Sitemap Vocabulary |
| [**getContentChangeKeywords()**](AmICitedReportsApi.md#getContentChangeKeywords) | **GET** /v2/amicited/reports/content-changes/keywords | Get Content Change Keywords |
| [**getContentChanges()**](AmICitedReportsApi.md#getContentChanges) | **GET** /v2/amicited/reports/content-changes | Get Content Changes |
| [**getContentKeywordPagePairs()**](AmICitedReportsApi.md#getContentKeywordPagePairs) | **GET** /v2/amicited/reports/content-keyword-page-pairs | Get Content Keyword Page Pairs |
| [**getCtrGap()**](AmICitedReportsApi.md#getCtrGap) | **GET** /v2/amicited/reports/ctr-gap | Get Ctr Gap |
| [**getIndexBloat()**](AmICitedReportsApi.md#getIndexBloat) | **GET** /v2/amicited/reports/index-bloat | Get Index Bloat |
| [**getIndexBloatZeroImpressionsTimeline()**](AmICitedReportsApi.md#getIndexBloatZeroImpressionsTimeline) | **GET** /v2/amicited/reports/index-bloat/zero-impressions-timeline | Get Index Bloat Zero Impressions Timeline |
| [**getIntentSeries()**](AmICitedReportsApi.md#getIntentSeries) | **GET** /v2/amicited/reports/intent-series | Get Intent Series |
| [**getInverseGap()**](AmICitedReportsApi.md#getInverseGap) | **GET** /v2/amicited/reports/citation-gap/inverse | Get Inverse Gap |
| [**getInverseGapPrompts()**](AmICitedReportsApi.md#getInverseGapPrompts) | **GET** /v2/amicited/reports/citation-gap/inverse/prompts | Get Inverse Gap Prompts |
| [**getInvisibleWinners()**](AmICitedReportsApi.md#getInvisibleWinners) | **GET** /v2/amicited/reports/citation-gap/invisible-winners | Get Invisible Winners |
| [**getKeywordPagePairs()**](AmICitedReportsApi.md#getKeywordPagePairs) | **GET** /v2/amicited/reports/keyword-page-pairs | Get Keyword Page Pairs |
| [**getNgrams()**](AmICitedReportsApi.md#getNgrams) | **GET** /v2/amicited/reports/ngrams | Get Ngrams |
| [**getOpportunitiesOverview()**](AmICitedReportsApi.md#getOpportunitiesOverview) | **GET** /v2/amicited/reports/opportunities-overview | Get Opportunities Overview |
| [**getPageFamilyHealth()**](AmICitedReportsApi.md#getPageFamilyHealth) | **GET** /v2/amicited/reports/page-families/health | Get Page Family Health |
| [**getPageFamilyMarketRollup()**](AmICitedReportsApi.md#getPageFamilyMarketRollup) | **GET** /v2/amicited/reports/page-families/market-rollup | Get Page Family Market Rollup |
| [**getPageFamilyRelationTimeline()**](AmICitedReportsApi.md#getPageFamilyRelationTimeline) | **GET** /v2/amicited/reports/page-families/timeline | Get Page Family Relation Timeline |
| [**getPageFamilyTraffic()**](AmICitedReportsApi.md#getPageFamilyTraffic) | **GET** /v2/amicited/reports/page-families/traffic | Get Page Family Traffic |
| [**getPageFamilyTranslationGaps()**](AmICitedReportsApi.md#getPageFamilyTranslationGaps) | **GET** /v2/amicited/reports/page-families/translation-gaps | Get Page Family Translation Gaps |
| [**getPaidGaps()**](AmICitedReportsApi.md#getPaidGaps) | **GET** /v2/amicited/reports/paid-gaps | Get Paid Gaps |
| [**getPaidKeywordPagePairs()**](AmICitedReportsApi.md#getPaidKeywordPagePairs) | **GET** /v2/amicited/reports/paid-keyword-page-pairs | Get Paid Keyword Page Pairs |
| [**getPositionMoverCauses()**](AmICitedReportsApi.md#getPositionMoverCauses) | **GET** /v2/amicited/reports/position-movers/causes | Get Position Mover Causes |
| [**getPositionMoverCounts()**](AmICitedReportsApi.md#getPositionMoverCounts) | **GET** /v2/amicited/reports/position-movers/counts | Get Position Mover Counts |
| [**getPositionMoverCrossing()**](AmICitedReportsApi.md#getPositionMoverCrossing) | **GET** /v2/amicited/reports/position-movers/segments/crossing | Get Position Mover Crossing |
| [**getPositionMoverDailyCounts()**](AmICitedReportsApi.md#getPositionMoverDailyCounts) | **GET** /v2/amicited/reports/position-movers/daily-counts | Get Position Mover Daily Counts |
| [**getPositionMoverSegments()**](AmICitedReportsApi.md#getPositionMoverSegments) | **GET** /v2/amicited/reports/position-movers/segments | Get Position Mover Segments |
| [**getPositionMovers()**](AmICitedReportsApi.md#getPositionMovers) | **GET** /v2/amicited/reports/position-movers | Get Position Movers |
| [**getQuadrant()**](AmICitedReportsApi.md#getQuadrant) | **GET** /v2/amicited/reports/quadrant | Get Quadrant |
| [**getQueryCoverage()**](AmICitedReportsApi.md#getQueryCoverage) | **GET** /v2/amicited/reports/query-coverage | Get Query Coverage |
| [**getQueryCoverageSummary()**](AmICitedReportsApi.md#getQueryCoverageSummary) | **GET** /v2/amicited/reports/query-coverage/summary | Get Query Coverage Summary |
| [**getShareOfSearch()**](AmICitedReportsApi.md#getShareOfSearch) | **GET** /v2/amicited/reports/share-of-search | Get Share Of Search |
| [**getSiteOperators()**](AmICitedReportsApi.md#getSiteOperators) | **GET** /v2/amicited/reports/site-operators | Get Site Operators |
| [**getStrikingDistance()**](AmICitedReportsApi.md#getStrikingDistance) | **GET** /v2/amicited/reports/striking-distance | Get Striking Distance |
| [**getTrafficSeries()**](AmICitedReportsApi.md#getTrafficSeries) | **GET** /v2/amicited/reports/traffic-series | Get Traffic Series |
| [**getTrafficSources()**](AmICitedReportsApi.md#getTrafficSources) | **GET** /v2/amicited/reports/traffic-sources | Get Traffic Sources |
| [**getUnifiedPages()**](AmICitedReportsApi.md#getUnifiedPages) | **GET** /v2/amicited/reports/pages | Get Unified Pages |


## `getAuthority()`

```php
getAuthority($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date, $scope, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\AmICitedAuthorityResponse
```

Get Authority

Return the backlink authority of the domain, its pages and its rivals.  One list rather than a route per kind, because the question is comparative: a score of 412 means nothing until the competitors tracked beside it are on the same page. A metric the vendor did not report stays null, and a row whose values were measured before the day it is filed under says so with ``carried_forward``, since snapshots are taken monthly rather than daily.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$scope = new \FlowHunt\Model\\FlowHunt\Model\AuthorityScopeFilter(); // \FlowHunt\Model\AuthorityScopeFilter
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\AuthoritySort(); // \FlowHunt\Model\AuthoritySort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getAuthority($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date, $scope, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getAuthority: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **scope** | [**\FlowHunt\Model\AuthorityScopeFilter**](../Model/.md)|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\AuthoritySort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AmICitedAuthorityResponse**](../Model/AmICitedAuthorityResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAuthorityCorrelation()`

```php
getAuthorityCorrelation($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date, $prompt_id, $offset, $limit, $sort_by, $sort_order): \FlowHunt\Model\AmICitedAuthorityCorrelationResponse
```

Get Authority Correlation

Return how backlink authority lines up with Google rank for this domain.  Every host that appeared on a Google SERP for this domain's prompts over the window, banded against the authority and the backlinks behind it, with a Spearman coefficient for each. The response always states its coverage: we measure tracked domains and named competitors rather than the web, so the charts rest on a subset and a reader has to be able to see how large it is.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$prompt_id = 'prompt_id_example'; // string
$offset = 0; // int
$limit = 50; // int
$sort_by = 'authority_score'; // string
$sort_order = 'desc'; // string

try {
    $result = $apiInstance->getAuthorityCorrelation($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date, $prompt_id, $offset, $limit, $sort_by, $sort_order);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getAuthorityCorrelation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **prompt_id** | **string**|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |
| **sort_by** | **string**|  | [optional] [default to &#39;authority_score&#39;] |
| **sort_order** | **string**|  | [optional] [default to &#39;desc&#39;] |

### Return type

[**\FlowHunt\Model\AmICitedAuthorityCorrelationResponse**](../Model/AmICitedAuthorityCorrelationResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAuthorityPositions()`

```php
getAuthorityPositions($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date, $prompt_id): \FlowHunt\Model\AmICitedAuthorityPositionsResponse
```

Get Authority Positions

Return the newest AI-citation positions against the cited host's authority.  Includes the existing newest-first capped citations, full-window position totals per host and engine, and the positioned citation count of the own domain and each tracked competitor per engine.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$prompt_id = 'prompt_id_example'; // string

try {
    $result = $apiInstance->getAuthorityPositions($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date, $prompt_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getAuthorityPositions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **prompt_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedAuthorityPositionsResponse**](../Model/AmICitedAuthorityPositionsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCannibalizationQueries()`

```php
getCannibalizationQueries($start_date, $end_date, $workspace_id, $domain_id, $platform, $filter, $comparison_start_date, $comparison_end_date, $limit, $offset, $sort): \FlowHunt\Model\CannibalizationQueriesResponse
```

Get Cannibalization Queries

Return one page of queries ranked by more than one URL.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$platform = new \FlowHunt\Model\\FlowHunt\Model\WarehousePlatform(); // \FlowHunt\Model\WarehousePlatform
$filter = array('filter_example'); // string[]
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$limit = 50; // int
$offset = 0; // int
$sort = new \FlowHunt\Model\\FlowHunt\Model\CannibalizationSort(); // \FlowHunt\Model\CannibalizationSort

try {
    $result = $apiInstance->getCannibalizationQueries($start_date, $end_date, $workspace_id, $domain_id, $platform, $filter, $comparison_start_date, $comparison_end_date, $limit, $offset, $sort);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getCannibalizationQueries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **platform** | [**\FlowHunt\Model\WarehousePlatform**](../Model/.md)|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |
| **sort** | [**\FlowHunt\Model\CannibalizationSort**](../Model/.md)|  | [optional] |

### Return type

[**\FlowHunt\Model\CannibalizationQueriesResponse**](../Model/CannibalizationQueriesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCannibalizationQuery()`

```php
getCannibalizationQuery($start_date, $end_date, $workspace_id, $domain_id, $platform, $query, $comparison_start_date, $comparison_end_date): \FlowHunt\Model\CannibalizationDetailResponse
```

Get Cannibalization Query

Return every URL competing on one query, with its daily positions.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$platform = new \FlowHunt\Model\\FlowHunt\Model\WarehousePlatform(); // \FlowHunt\Model\WarehousePlatform
$query = 'query_example'; // string
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive

try {
    $result = $apiInstance->getCannibalizationQuery($start_date, $end_date, $workspace_id, $domain_id, $platform, $query, $comparison_start_date, $comparison_end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getCannibalizationQuery: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **platform** | [**\FlowHunt\Model\WarehousePlatform**](../Model/.md)|  | |
| **query** | **string**|  | |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |

### Return type

[**\FlowHunt\Model\CannibalizationDetailResponse**](../Model/CannibalizationDetailResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCannibalizationTrend()`

```php
getCannibalizationTrend($start_date, $end_date, $workspace_id, $domain_id, $platform, $filter, $comparison_start_date, $comparison_end_date): \FlowHunt\Model\CannibalizationTrendResponse
```

Get Cannibalization Trend

Return how many queries had more than one ranking URL on each day.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$platform = new \FlowHunt\Model\\FlowHunt\Model\WarehousePlatform(); // \FlowHunt\Model\WarehousePlatform
$filter = array('filter_example'); // string[]
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive

try {
    $result = $apiInstance->getCannibalizationTrend($start_date, $end_date, $workspace_id, $domain_id, $platform, $filter, $comparison_start_date, $comparison_end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getCannibalizationTrend: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **platform** | [**\FlowHunt\Model\WarehousePlatform**](../Model/.md)|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |

### Return type

[**\FlowHunt\Model\CannibalizationTrendResponse**](../Model/CannibalizationTrendResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCompetitorSitemapStructure()`

```php
getCompetitorSitemapStructure($workspace_id, $domain_id, $offset, $limit, $depth): \FlowHunt\Model\AmICitedCompetitorStructureResponse
```

Get Competitor Sitemap Structure

Return structural summaries and competitor-only section gaps.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$offset = 0; // int
$limit = 100; // int
$depth = 1; // int

try {
    $result = $apiInstance->getCompetitorSitemapStructure($workspace_id, $domain_id, $offset, $limit, $depth);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getCompetitorSitemapStructure: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 100] |
| **depth** | **int**|  | [optional] [default to 1] |

### Return type

[**\FlowHunt\Model\AmICitedCompetitorStructureResponse**](../Model/AmICitedCompetitorStructureResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCompetitorSitemapVelocity()`

```php
getCompetitorSitemapVelocity($workspace_id, $domain_id, $offset, $limit, $days, $start_date, $end_date, $depth, $include_restamped): \FlowHunt\Model\AmICitedCompetitorVelocityResponse
```

Get Competitor Sitemap Velocity

Return host and section publishing velocity over a preset or custom window.  ``start_date`` and ``end_date`` (ISO dates, both required, at most 3660 days) override the ``days`` preset.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$offset = 0; // int
$limit = 100; // int
$days = 30; // int
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day (UTC) of a custom range; needs end_date
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day (UTC) of a custom range of at most 3660 days; overrides days
$depth = 1; // int
$include_restamped = false; // bool

try {
    $result = $apiInstance->getCompetitorSitemapVelocity($workspace_id, $domain_id, $offset, $limit, $days, $start_date, $end_date, $depth, $include_restamped);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getCompetitorSitemapVelocity: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 100] |
| **days** | **int**|  | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day (UTC) of a custom range; needs end_date | [optional] |
| **end_date** | **\DateTime**| Last day (UTC) of a custom range of at most 3660 days; overrides days | [optional] |
| **depth** | **int**|  | [optional] [default to 1] |
| **include_restamped** | **bool**|  | [optional] [default to false] |

### Return type

[**\FlowHunt\Model\AmICitedCompetitorVelocityResponse**](../Model/AmICitedCompetitorVelocityResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCompetitorSitemapVocabulary()`

```php
getCompetitorSitemapVocabulary($workspace_id, $domain_id, $offset, $limit, $words, $only_gaps): \FlowHunt\Model\AmICitedCompetitorVocabularyResponse
```

Get Competitor Sitemap Vocabulary

Return URL-path vocabulary shared by or missing from the customer's site.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$offset = 0; // int
$limit = 100; // int
$words = 2; // int
$only_gaps = false; // bool

try {
    $result = $apiInstance->getCompetitorSitemapVocabulary($workspace_id, $domain_id, $offset, $limit, $words, $only_gaps);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getCompetitorSitemapVocabulary: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 100] |
| **words** | **int**|  | [optional] [default to 2] |
| **only_gaps** | **bool**|  | [optional] [default to false] |

### Return type

[**\FlowHunt\Model\AmICitedCompetitorVocabularyResponse**](../Model/AmICitedCompetitorVocabularyResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getContentChangeKeywords()`

```php
getContentChangeKeywords($workspace_id, $domain_id, $page, $changed_on): \FlowHunt\Model\AmICitedContentChangeKeywordsResponse
```

Get Content Change Keywords

Return the queries one changed page was shown for either side of its change.  How many in each window, which were gained and lost, and how many per day. Its own read because counting keywords for every changed page costs a scan of the keyword mart the report could not afford on every load.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$page = 'page_example'; // string
$changed_on = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime

try {
    $result = $apiInstance->getContentChangeKeywords($workspace_id, $domain_id, $page, $changed_on);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getContentChangeKeywords: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **page** | **string**|  | |
| **changed_on** | **\DateTime**|  | |

### Return type

[**\FlowHunt\Model\AmICitedContentChangeKeywordsResponse**](../Model/AmICitedContentChangeKeywordsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getContentChanges()`

```php
getContentChanges($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $platform, $change_types, $directory, $include_restamped, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\AmICitedContentChangesResponse
```

Get Content Changes

Return whether the content work done in the window is earning traffic.  One row per URL we published or edited, dated by the day we observed the change rather than by what the CMS claims, with everything the page earned from that day onward. The scorecards lead with the hit rate: what share of the work old enough to judge earned anything at all. The cohort matrix shows each month's work month by month afterwards, in clicks, in average position and in how many of that month's pages were shown or earned a click. A rank that improves while clicks stay flat is a snippet problem, a rank that does not move is a content problem, and a click total carried by a handful of the month's pages is a third thing again.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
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
$platform = 'platform_example'; // string
$change_types = array(new \FlowHunt\Model\\FlowHunt\Model\ContentChangeType()); // \FlowHunt\Model\ContentChangeType[]
$directory = '/'; // string
$include_restamped = false; // bool
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\ContentChangeSort(); // \FlowHunt\Model\ContentChangeSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getContentChanges($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $platform, $change_types, $directory, $include_restamped, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getContentChanges: ', $e->getMessage(), PHP_EOL;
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
| **platform** | **string**|  | [optional] |
| **change_types** | [**\FlowHunt\Model\ContentChangeType[]**](../Model/\FlowHunt\Model\ContentChangeType.md)|  | [optional] |
| **directory** | **string**|  | [optional] [default to &#39;/&#39;] |
| **include_restamped** | **bool**|  | [optional] [default to false] |
| **sort_by** | [**\FlowHunt\Model\ContentChangeSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AmICitedContentChangesResponse**](../Model/AmICitedContentChangesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getContentKeywordPagePairs()`

```php
getContentKeywordPagePairs($start_date, $end_date, $workspace_id, $domain_id, $page_filter, $comparison_start_date, $comparison_end_date, $elements, $words, $min_occurrences, $keyword_contains, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\AmICitedContentKeywordPagePairsResponse
```

Get Content Keyword Page Pairs

Return the phrases a domain's own pages use about themselves.  The wording each crawled page repeats in its ``h1``, ``h2``, ``h3`` and paragraphs, read as candidate keywords for that page. Feeds the link-rule import wizard's content tab, which is the only one that answers for a page with no search traffic -- and an orphan page usually has none. Needs a finished site audit for the domain; without one the request is refused with the reason rather than answered empty.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$page_filter = array('page_filter_example'); // string[]
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$elements = array('elements_example'); // string[]
$words = 3; // int
$min_occurrences = 3; // int
$keyword_contains = 'keyword_contains_example'; // string
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\ContentKeywordPagePairSort(); // \FlowHunt\Model\ContentKeywordPagePairSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getContentKeywordPagePairs($start_date, $end_date, $workspace_id, $domain_id, $page_filter, $comparison_start_date, $comparison_end_date, $elements, $words, $min_occurrences, $keyword_contains, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getContentKeywordPagePairs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **page_filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **elements** | [**string[]**](../Model/string.md)|  | [optional] |
| **words** | **int**|  | [optional] [default to 3] |
| **min_occurrences** | **int**|  | [optional] [default to 3] |
| **keyword_contains** | **string**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\ContentKeywordPagePairSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AmICitedContentKeywordPagePairsResponse**](../Model/AmICitedContentKeywordPagePairsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCtrGap()`

```php
getCtrGap($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $altitude, $position_min, $position_max, $min_impressions, $min_gap_ratio, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\AmICitedCtrGapResponse
```

Get Ctr Gap

Return the queries or pages earning less than this site's own CTR curve.  Rows in the requested position band whose measured click-through rate is materially below what this domain achieves at that rank, in that country, on that device — and, for pages, in that section. Ordered by the clicks the gap is costing rather than by the percentage-point difference. The response names the fit it measured against, and says plainly that SERP features can suppress a click-through rate independently of the listing's copy.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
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
$altitude = new \FlowHunt\Model\\FlowHunt\Model\CtrGapAltitude(); // \FlowHunt\Model\CtrGapAltitude
$position_min = 1.0; // float
$position_max = 10.0; // float
$min_impressions = 100; // int
$min_gap_ratio = 0.2; // float
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\CtrGapSort(); // \FlowHunt\Model\CtrGapSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getCtrGap($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $altitude, $position_min, $position_max, $min_impressions, $min_gap_ratio, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getCtrGap: ', $e->getMessage(), PHP_EOL;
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
| **altitude** | [**\FlowHunt\Model\CtrGapAltitude**](../Model/.md)|  | [optional] |
| **position_min** | **float**|  | [optional] [default to 1.0] |
| **position_max** | **float**|  | [optional] [default to 10.0] |
| **min_impressions** | **int**|  | [optional] [default to 100] |
| **min_gap_ratio** | **float**|  | [optional] [default to 0.2] |
| **sort_by** | [**\FlowHunt\Model\CtrGapSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AmICitedCtrGapResponse**](../Model/AmICitedCtrGapResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getIndexBloat()`

```php
getIndexBloat($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $directory, $min_impressions, $max_clicks, $deep_position, $last_impression_before, $refresh_verdicts, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\AmICitedIndexBloatResponse
```

Get Index Bloat

Return the pages that are shown and earn nothing, or stopped being shown.  One row per URL per engine, in one of two states: shown in the window at or above the impression floor and at or below the click floor, or shown before the window and not inside it. Each row carries whatever index verdict the product already holds for that URL, and the response says how many rows have none yet, so a blank cell reads as \"not asked\" rather than \"not indexed\". Ordered by lifetime impressions, because the biggest wasted exposure is the best place to start.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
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
$directory = '/'; // string
$min_impressions = 100; // int
$max_clicks = 0; // int
$deep_position = 20.0; // float
$last_impression_before = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$refresh_verdicts = false; // bool
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\IndexBloatSort(); // \FlowHunt\Model\IndexBloatSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getIndexBloat($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $directory, $min_impressions, $max_clicks, $deep_position, $last_impression_before, $refresh_verdicts, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getIndexBloat: ', $e->getMessage(), PHP_EOL;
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
| **directory** | **string**|  | [optional] [default to &#39;/&#39;] |
| **min_impressions** | **int**|  | [optional] [default to 100] |
| **max_clicks** | **int**|  | [optional] [default to 0] |
| **deep_position** | **float**|  | [optional] [default to 20.0] |
| **last_impression_before** | **\DateTime**|  | [optional] |
| **refresh_verdicts** | **bool**|  | [optional] [default to false] |
| **sort_by** | [**\FlowHunt\Model\IndexBloatSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AmICitedIndexBloatResponse**](../Model/AmICitedIndexBloatResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getIndexBloatZeroImpressionsTimeline()`

```php
getIndexBloatZeroImpressionsTimeline($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date, $directory): \FlowHunt\Model\AmICitedIndexBloatTimelineResponse
```

Get Index Bloat Zero Impressions Timeline

Return how many sitemap-listed URLs drew no impressions, per day.  One point per day per connected organic engine, over every URL the presence mart has ever seen shown for this domain that the sitemap ledger currently lists -- not the index-bloat candidate set, and not gated by its thresholds.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$directory = '/'; // string

try {
    $result = $apiInstance->getIndexBloatZeroImpressionsTimeline($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date, $directory);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getIndexBloatZeroImpressionsTimeline: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **directory** | **string**|  | [optional] [default to &#39;/&#39;] |

### Return type

[**\FlowHunt\Model\AmICitedIndexBloatTimelineResponse**](../Model/AmICitedIndexBloatTimelineResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getIntentSeries()`

```php
getIntentSeries($workspace_id, $domain_id, $start_date, $end_date): \FlowHunt\Model\AmICitedIntentSeriesResponse
```

Get Intent Series

Return a window of ranked keywords, banded by search intent.  Nine bands, one per intent in the closed set plus `unlabelled` for a keyword the classification pass has not reached yet -- the two beside `KeywordRankBandsChart`'s own `keywords` series on the unified keywords page.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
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
    $result = $apiInstance->getIntentSeries($workspace_id, $domain_id, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getIntentSeries: ', $e->getMessage(), PHP_EOL;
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

[**\FlowHunt\Model\AmICitedIntentSeriesResponse**](../Model/AmICitedIntentSeriesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getInverseGap()`

```php
getInverseGap($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date, $min_position, $min_citations, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\AmICitedInverseGapResponse
```

Get Inverse Gap

Return our URLs the assistants cite that rank poorly or not at all.  The other direction of the same gap: answer quality is present and authority is not, which is a linking and promotion problem rather than a content one. A URL the warehouse has never seen keeps a null position — \"not ranking\" is the finding, and 0 would read as \"ranked first\".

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$min_position = 20.0; // float
$min_citations = 1; // int
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\InverseGapSort(); // \FlowHunt\Model\InverseGapSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getInverseGap($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date, $min_position, $min_citations, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getInverseGap: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **min_position** | **float**|  | [optional] [default to 20.0] |
| **min_citations** | **int**|  | [optional] [default to 1] |
| **sort_by** | [**\FlowHunt\Model\InverseGapSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AmICitedInverseGapResponse**](../Model/AmICitedInverseGapResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getInverseGapPrompts()`

```php
getInverseGapPrompts($start_date, $end_date, $workspace_id, $domain_id, $url, $comparison_start_date, $comparison_end_date, $offset, $limit): \FlowHunt\Model\AmICitedInverseGapPromptsResponse
```

Get Inverse Gap Prompts

Return tracked prompts whose AI answers cited one exact URL.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$url = 'url_example'; // string
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$offset = 0; // int
$limit = 25; // int

try {
    $result = $apiInstance->getInverseGapPrompts($start_date, $end_date, $workspace_id, $domain_id, $url, $comparison_start_date, $comparison_end_date, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getInverseGapPrompts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **url** | **string**|  | |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 25] |

### Return type

[**\FlowHunt\Model\AmICitedInverseGapPromptsResponse**](../Model/AmICitedInverseGapPromptsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getInvisibleWinners()`

```php
getInvisibleWinners($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date, $max_position, $min_impressions, $max_citation_rate, $include_low_confidence, $sort_by, $sort_order, $offset, $limit, $intent): \FlowHunt\Model\AmICitedInvisibleWinnersResponse
```

Get Invisible Winners

Return queries we rank at the top of and the assistants never cite.  Every rate is a proportion over the runs behind it, with a Wilson interval, and a query whose prompts have not been run enough times arrives marked with a null rate rather than shown as zero. ``include_low_confidence=false`` withholds those. The response repeats the thresholds it selected on and carries the statement that rank and citation are near-independent signals.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$max_position = 10.0; // float
$min_impressions = 1; // int
$max_citation_rate = 0.2; // float
$include_low_confidence = true; // bool
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\InvisibleWinnerSort(); // \FlowHunt\Model\InvisibleWinnerSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int
$intent = 'intent_example'; // string

try {
    $result = $apiInstance->getInvisibleWinners($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date, $max_position, $min_impressions, $max_citation_rate, $include_low_confidence, $sort_by, $sort_order, $offset, $limit, $intent);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getInvisibleWinners: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **max_position** | **float**|  | [optional] [default to 10.0] |
| **min_impressions** | **int**|  | [optional] [default to 1] |
| **max_citation_rate** | **float**|  | [optional] [default to 0.2] |
| **include_low_confidence** | **bool**|  | [optional] [default to true] |
| **sort_by** | [**\FlowHunt\Model\InvisibleWinnerSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |
| **intent** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedInvisibleWinnersResponse**](../Model/AmICitedInvisibleWinnersResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getKeywordPagePairs()`

```php
getKeywordPagePairs($start_date, $end_date, $workspace_id, $domain_id, $page_filter, $filter, $comparison_start_date, $comparison_end_date, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\AmICitedKeywordPagePairsResponse
```

Get Keyword Page Pairs

Return one page of (keyword, page) pairs the domain already ranks for.  Which pages already rank for which searches, aggregated across country, device and every connected engine. Feeds the link-rule import dialog: the reader filters and sorts this list, then hands the rows it picks to the existing bulk-create path.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$page_filter = array('page_filter_example'); // string[]
$filter = array('filter_example'); // string[]
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\KeywordPagePairSort(); // \FlowHunt\Model\KeywordPagePairSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getKeywordPagePairs($start_date, $end_date, $workspace_id, $domain_id, $page_filter, $filter, $comparison_start_date, $comparison_end_date, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getKeywordPagePairs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **page_filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **sort_by** | [**\FlowHunt\Model\KeywordPagePairSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AmICitedKeywordPagePairsResponse**](../Model/AmICitedKeywordPagePairsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getNgrams()`

```php
getNgrams($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $channel, $size, $limit, $graph_words): \FlowHunt\Model\AmICitedNGramsResponse
```

Get Ngrams

Return the wording that recurs across one channel's search terms.  One response shape for both channels — organic queries and paid search terms — because the phrase counting is the same question on either side of search. The counts describe the top ``max_terms`` terms by impressions, and ``truncated`` says when that cap cut the input.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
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
$channel = new \FlowHunt\Model\\FlowHunt\Model\NGramChannel(); // \FlowHunt\Model\NGramChannel
$size = 3; // int
$limit = 500; // int
$graph_words = 40; // int

try {
    $result = $apiInstance->getNgrams($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $channel, $size, $limit, $graph_words);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getNgrams: ', $e->getMessage(), PHP_EOL;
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
| **channel** | [**\FlowHunt\Model\NGramChannel**](../Model/.md)|  | [optional] |
| **size** | **int**|  | [optional] [default to 3] |
| **limit** | **int**|  | [optional] [default to 500] |
| **graph_words** | **int**|  | [optional] [default to 40] |

### Return type

[**\FlowHunt\Model\AmICitedNGramsResponse**](../Model/AmICitedNGramsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getOpportunitiesOverview()`

```php
getOpportunitiesOverview($workspace_id, $domain_id, $start_date, $end_date): \FlowHunt\Model\AmICitedOpportunitiesResponse
```

Get Opportunities Overview

What to fix first, from at most twenty rows per opportunity source.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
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
    $result = $apiInstance->getOpportunitiesOverview($workspace_id, $domain_id, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getOpportunitiesOverview: ', $e->getMessage(), PHP_EOL;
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

[**\FlowHunt\Model\AmICitedOpportunitiesResponse**](../Model/AmICitedOpportunitiesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPageFamilyHealth()`

```php
getPageFamilyHealth($workspace_id, $domain_ids, $start_date, $end_date, $search, $descending, $limit, $offset): \FlowHunt\Model\PageFamilyHealthResponse
```

Get Page Family Health

Return one page of every hreflang/canonical anomaly, per check.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_ids = array('domain_ids_example'); // string[] | Repeat to filter to families touching any of these domains; omit for the whole workspace
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$search = 'search_example'; // string | Match against any URL involved
$descending = false; // bool | Order every check by URL, Z to A
$limit = 50; // int
$offset = 0; // int

try {
    $result = $apiInstance->getPageFamilyHealth($workspace_id, $domain_ids, $start_date, $end_date, $search, $descending, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getPageFamilyHealth: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_ids** | [**string[]**](../Model/string.md)| Repeat to filter to families touching any of these domains; omit for the whole workspace | [optional] |
| **start_date** | **\DateTime**| First day of the window | [optional] |
| **end_date** | **\DateTime**| Last day of the window, inclusive | [optional] |
| **search** | **string**| Match against any URL involved | [optional] |
| **descending** | **bool**| Order every check by URL, Z to A | [optional] [default to false] |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\FlowHunt\Model\PageFamilyHealthResponse**](../Model/PageFamilyHealthResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPageFamilyMarketRollup()`

```php
getPageFamilyMarketRollup($workspace_id, $domain_ids, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $search, $language, $min_impressions, $sort_by, $descending): \FlowHunt\Model\MarketRollupResponse
```

Get Page Family Market Rollup

Return traffic by hreflang language across the workspace.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_ids = array('domain_ids_example'); // string[] | Repeat to filter to families touching any of these domains; omit for the whole workspace
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$search = 'search_example'; // string | Match against the language
$language = 'language_example'; // string | Keep only rows in this hreflang language
$min_impressions = 56; // int | Keep only rows at or above this many organic impressions
$sort_by = 'organic_clicks'; // string
$descending = true; // bool

try {
    $result = $apiInstance->getPageFamilyMarketRollup($workspace_id, $domain_ids, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $search, $language, $min_impressions, $sort_by, $descending);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getPageFamilyMarketRollup: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_ids** | [**string[]**](../Model/string.md)| Repeat to filter to families touching any of these domains; omit for the whole workspace | [optional] |
| **start_date** | **\DateTime**| First day of the window | [optional] |
| **end_date** | **\DateTime**| Last day of the window, inclusive | [optional] |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **search** | **string**| Match against the language | [optional] |
| **language** | **string**| Keep only rows in this hreflang language | [optional] |
| **min_impressions** | **int**| Keep only rows at or above this many organic impressions | [optional] |
| **sort_by** | **string**|  | [optional] [default to &#39;organic_clicks&#39;] |
| **descending** | **bool**|  | [optional] [default to true] |

### Return type

[**\FlowHunt\Model\MarketRollupResponse**](../Model/MarketRollupResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPageFamilyRelationTimeline()`

```php
getPageFamilyRelationTimeline($workspace_id, $domain_ids, $search, $relation, $hreflang, $source, $sort_by, $descending, $limit, $offset): \FlowHunt\Model\RelationTimelineResponse
```

Get Page Family Relation Timeline

Return one page of the workspace's edges, with their change dates.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_ids = array('domain_ids_example'); // string[] | Repeat to filter to families touching any of these domains; omit for the whole workspace
$search = 'search_example'; // string | Match against the source or target URL
$relation = 'relation_example'; // string | Keep only canonical or only alternate declarations
$hreflang = 'hreflang_example'; // string | Keep only declarations carrying this hreflang
$source = 'source_example'; // string | Where the run read it: html, sitemap or http
$sort_by = 'changed_on'; // string
$descending = true; // bool
$limit = 50; // int
$offset = 0; // int

try {
    $result = $apiInstance->getPageFamilyRelationTimeline($workspace_id, $domain_ids, $search, $relation, $hreflang, $source, $sort_by, $descending, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getPageFamilyRelationTimeline: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_ids** | [**string[]**](../Model/string.md)| Repeat to filter to families touching any of these domains; omit for the whole workspace | [optional] |
| **search** | **string**| Match against the source or target URL | [optional] |
| **relation** | **string**| Keep only canonical or only alternate declarations | [optional] |
| **hreflang** | **string**| Keep only declarations carrying this hreflang | [optional] |
| **source** | **string**| Where the run read it: html, sitemap or http | [optional] |
| **sort_by** | **string**|  | [optional] [default to &#39;changed_on&#39;] |
| **descending** | **bool**|  | [optional] [default to true] |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\FlowHunt\Model\RelationTimelineResponse**](../Model/RelationTimelineResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPageFamilyTraffic()`

```php
getPageFamilyTraffic($workspace_id, $domain_ids, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $search, $urls, $language, $min_impressions, $min_members, $sort_by, $descending, $limit, $offset): \FlowHunt\Model\PageFamilyTrafficResponse
```

Get Page Family Traffic

Return one page of the workspace's families, with their summed traffic.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_ids = array('domain_ids_example'); // string[] | Repeat to filter to families touching any of these domains; omit for the whole workspace
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$search = 'search_example'; // string | Match against any member URL
$urls = array('urls_example'); // string[] | Keep only families with a member at one of these exact URLs
$language = 'language_example'; // string | Keep only rows in this hreflang language
$min_impressions = 56; // int | Keep only rows at or above this many organic impressions
$min_members = 56; // int | Keep only families with at least this many members
$sort_by = 'organic_clicks'; // string
$descending = true; // bool
$limit = 50; // int
$offset = 0; // int

try {
    $result = $apiInstance->getPageFamilyTraffic($workspace_id, $domain_ids, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $search, $urls, $language, $min_impressions, $min_members, $sort_by, $descending, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getPageFamilyTraffic: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_ids** | [**string[]**](../Model/string.md)| Repeat to filter to families touching any of these domains; omit for the whole workspace | [optional] |
| **start_date** | **\DateTime**| First day of the window | [optional] |
| **end_date** | **\DateTime**| Last day of the window, inclusive | [optional] |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **search** | **string**| Match against any member URL | [optional] |
| **urls** | [**string[]**](../Model/string.md)| Keep only families with a member at one of these exact URLs | [optional] |
| **language** | **string**| Keep only rows in this hreflang language | [optional] |
| **min_impressions** | **int**| Keep only rows at or above this many organic impressions | [optional] |
| **min_members** | **int**| Keep only families with at least this many members | [optional] |
| **sort_by** | **string**|  | [optional] [default to &#39;organic_clicks&#39;] |
| **descending** | **bool**|  | [optional] [default to true] |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\FlowHunt\Model\PageFamilyTrafficResponse**](../Model/PageFamilyTrafficResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPageFamilyTranslationGaps()`

```php
getPageFamilyTranslationGaps($workspace_id, $domain_ids, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $search, $missing_language, $min_head_clicks, $sort_by, $descending, $limit, $offset): \FlowHunt\Model\TranslationGapsResponse
```

Get Page Family Translation Gaps

Return one page of families missing a language most others carry.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_ids = array('domain_ids_example'); // string[] | Repeat to filter to families touching any of these domains; omit for the whole workspace
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$search = 'search_example'; // string | Match against the head URL
$missing_language = 'missing_language_example'; // string | Keep only families missing this language
$min_head_clicks = 56; // int | Keep only families whose head earns at least this many
$sort_by = 'head_organic_clicks'; // string
$descending = true; // bool
$limit = 50; // int
$offset = 0; // int

try {
    $result = $apiInstance->getPageFamilyTranslationGaps($workspace_id, $domain_ids, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $search, $missing_language, $min_head_clicks, $sort_by, $descending, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getPageFamilyTranslationGaps: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_ids** | [**string[]**](../Model/string.md)| Repeat to filter to families touching any of these domains; omit for the whole workspace | [optional] |
| **start_date** | **\DateTime**| First day of the window | [optional] |
| **end_date** | **\DateTime**| Last day of the window, inclusive | [optional] |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **search** | **string**| Match against the head URL | [optional] |
| **missing_language** | **string**| Keep only families missing this language | [optional] |
| **min_head_clicks** | **int**| Keep only families whose head earns at least this many | [optional] |
| **sort_by** | **string**|  | [optional] [default to &#39;head_organic_clicks&#39;] |
| **descending** | **bool**|  | [optional] [default to true] |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\FlowHunt\Model\TranslationGapsResponse**](../Model/TranslationGapsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPaidGaps()`

```php
getPaidGaps($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date, $min_impressions, $min_cost_micros, $include_brand, $include_closest_page, $search, $intent, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\AmICitedPaidGapsResponse
```

Get Paid Gaps

Return one page of search terms we pay for and have never ranked for.  Paid search terms with impressions in the window whose normalized keyword has never had an organic impression on any connected engine — a claim over all available organic history, not over the window. Ordered by cumulative historic spend, because the case for writing the page is the whole bill.  The response carries what the list cannot see: both networks withhold a large share of search terms, so `coverage` states the share of paid spend no visible term accounts for.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$min_impressions = 100; // int
$min_cost_micros = 0; // int
$include_brand = false; // bool
$include_closest_page = false; // bool
$search = 'search_example'; // string
$intent = 'intent_example'; // string
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\PaidGapsSort(); // \FlowHunt\Model\PaidGapsSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getPaidGaps($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date, $min_impressions, $min_cost_micros, $include_brand, $include_closest_page, $search, $intent, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getPaidGaps: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **min_impressions** | **int**|  | [optional] [default to 100] |
| **min_cost_micros** | **int**|  | [optional] [default to 0] |
| **include_brand** | **bool**|  | [optional] [default to false] |
| **include_closest_page** | **bool**|  | [optional] [default to false] |
| **search** | **string**|  | [optional] |
| **intent** | **string**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\PaidGapsSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AmICitedPaidGapsResponse**](../Model/AmICitedPaidGapsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPaidKeywordPagePairs()`

```php
getPaidKeywordPagePairs($start_date, $end_date, $workspace_id, $domain_id, $page_filter, $filter, $comparison_start_date, $comparison_end_date, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\AmICitedPaidKeywordPagePairsResponse
```

Get Paid Keyword Page Pairs

Return one page of (keyword, page) pairs the domain already pays for.  Which pages already receive paid clicks for which keywords, resolved from a keyword's own declared final URL when Google Ads reports one, or from the ad group's landing-page spend otherwise. Feeds the link-rule import dialog's paid tab, the same way the organic report feeds its organic one.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$page_filter = array('page_filter_example'); // string[]
$filter = array('filter_example'); // string[]
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\PaidKeywordPagePairSort(); // \FlowHunt\Model\PaidKeywordPagePairSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getPaidKeywordPagePairs($start_date, $end_date, $workspace_id, $domain_id, $page_filter, $filter, $comparison_start_date, $comparison_end_date, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getPaidKeywordPagePairs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **page_filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **sort_by** | [**\FlowHunt\Model\PaidKeywordPagePairSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AmICitedPaidKeywordPagePairsResponse**](../Model/AmICitedPaidKeywordPagePairsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPositionMoverCauses()`

```php
getPositionMoverCauses($start_date, $end_date, $comparison_start_date, $comparison_end_date, $workspace_id, $domain_id, $grain, $platform, $outcome, $position_threshold, $click_threshold, $page_type, $content_format, $content_angle, $keyword_contains, $url_contains, $country_limit, $filter_axis, $filter_value, $reason, $offset, $limit, $include_keyword_pages): \FlowHunt\Model\PositionMoverCausesResponse
```

Get Position Mover Causes

Return possible causes for the rows of the same movers read.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$grain = new \FlowHunt\Model\\FlowHunt\Model\PositionMoverGrain(); // \FlowHunt\Model\PositionMoverGrain
$platform = 'platform_example'; // string
$outcome = 'outcome_example'; // string
$position_threshold = 1.0; // float
$click_threshold = 0.0; // float
$page_type = 'page_type_example'; // string
$content_format = 'content_format_example'; // string
$content_angle = 'content_angle_example'; // string
$keyword_contains = 'keyword_contains_example'; // string
$url_contains = 'url_contains_example'; // string
$country_limit = 10; // int
$filter_axis = new \FlowHunt\Model\\FlowHunt\Model\PositionMoverSegmentAxis(); // \FlowHunt\Model\PositionMoverSegmentAxis
$filter_value = 'filter_value_example'; // string
$reason = new \FlowHunt\Model\\FlowHunt\Model\MoveReason(); // \FlowHunt\Model\MoveReason
$offset = 0; // int
$limit = 5000; // int
$include_keyword_pages = false; // bool

try {
    $result = $apiInstance->getPositionMoverCauses($start_date, $end_date, $comparison_start_date, $comparison_end_date, $workspace_id, $domain_id, $grain, $platform, $outcome, $position_threshold, $click_threshold, $page_type, $content_format, $content_angle, $keyword_contains, $url_contains, $country_limit, $filter_axis, $filter_value, $reason, $offset, $limit, $include_keyword_pages);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getPositionMoverCauses: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **comparison_start_date** | **\DateTime**|  | |
| **comparison_end_date** | **\DateTime**|  | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **grain** | [**\FlowHunt\Model\PositionMoverGrain**](../Model/.md)|  | |
| **platform** | **string**|  | [optional] |
| **outcome** | **string**|  | [optional] |
| **position_threshold** | **float**|  | [optional] [default to 1.0] |
| **click_threshold** | **float**|  | [optional] [default to 0.0] |
| **page_type** | **string**|  | [optional] |
| **content_format** | **string**|  | [optional] |
| **content_angle** | **string**|  | [optional] |
| **keyword_contains** | **string**|  | [optional] |
| **url_contains** | **string**|  | [optional] |
| **country_limit** | **int**|  | [optional] [default to 10] |
| **filter_axis** | [**\FlowHunt\Model\PositionMoverSegmentAxis**](../Model/.md)|  | [optional] |
| **filter_value** | **string**|  | [optional] |
| **reason** | [**\FlowHunt\Model\MoveReason**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 5000] |
| **include_keyword_pages** | **bool**|  | [optional] [default to false] |

### Return type

[**\FlowHunt\Model\PositionMoverCausesResponse**](../Model/PositionMoverCausesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPositionMoverCounts()`

```php
getPositionMoverCounts($start_date, $end_date, $comparison_start_date, $comparison_end_date, $workspace_id, $domain_id, $grain, $platform, $outcome, $position_threshold, $click_threshold, $page_type, $content_format, $content_angle, $keyword_contains, $url_contains): \FlowHunt\Model\PositionMoversCountsResponse
```

Get Position Mover Counts

Return thresholded mover counts at the requested entity grain.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$grain = new \FlowHunt\Model\\FlowHunt\Model\PositionMoverGrain(); // \FlowHunt\Model\PositionMoverGrain
$platform = 'platform_example'; // string
$outcome = 'outcome_example'; // string
$position_threshold = 1.0; // float
$click_threshold = 0.0; // float
$page_type = 'page_type_example'; // string
$content_format = 'content_format_example'; // string
$content_angle = 'content_angle_example'; // string
$keyword_contains = 'keyword_contains_example'; // string
$url_contains = 'url_contains_example'; // string

try {
    $result = $apiInstance->getPositionMoverCounts($start_date, $end_date, $comparison_start_date, $comparison_end_date, $workspace_id, $domain_id, $grain, $platform, $outcome, $position_threshold, $click_threshold, $page_type, $content_format, $content_angle, $keyword_contains, $url_contains);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getPositionMoverCounts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **comparison_start_date** | **\DateTime**|  | |
| **comparison_end_date** | **\DateTime**|  | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **grain** | [**\FlowHunt\Model\PositionMoverGrain**](../Model/.md)|  | |
| **platform** | **string**|  | [optional] |
| **outcome** | **string**|  | [optional] |
| **position_threshold** | **float**|  | [optional] [default to 1.0] |
| **click_threshold** | **float**|  | [optional] [default to 0.0] |
| **page_type** | **string**|  | [optional] |
| **content_format** | **string**|  | [optional] |
| **content_angle** | **string**|  | [optional] |
| **keyword_contains** | **string**|  | [optional] |
| **url_contains** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\PositionMoversCountsResponse**](../Model/PositionMoversCountsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPositionMoverCrossing()`

```php
getPositionMoverCrossing($start_date, $end_date, $comparison_start_date, $comparison_end_date, $workspace_id, $domain_id, $grain, $axis, $column_axis, $platform, $outcome, $position_threshold, $click_threshold, $page_type, $content_format, $content_angle, $keyword_contains, $url_contains, $country_limit, $filter_axis, $filter_value): \FlowHunt\Model\PositionMoverCrossingResponse
```

Get Position Mover Crossing

Return a two-axis mover cross-tab at the requested entity grain.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$grain = new \FlowHunt\Model\\FlowHunt\Model\PositionMoverGrain(); // \FlowHunt\Model\PositionMoverGrain
$axis = new \FlowHunt\Model\\FlowHunt\Model\PositionMoverSegmentAxis(); // \FlowHunt\Model\PositionMoverSegmentAxis
$column_axis = new \FlowHunt\Model\\FlowHunt\Model\PositionMoverSegmentAxis(); // \FlowHunt\Model\PositionMoverSegmentAxis
$platform = 'platform_example'; // string
$outcome = 'outcome_example'; // string
$position_threshold = 1.0; // float
$click_threshold = 0.0; // float
$page_type = 'page_type_example'; // string
$content_format = 'content_format_example'; // string
$content_angle = 'content_angle_example'; // string
$keyword_contains = 'keyword_contains_example'; // string
$url_contains = 'url_contains_example'; // string
$country_limit = 10; // int
$filter_axis = new \FlowHunt\Model\\FlowHunt\Model\PositionMoverSegmentAxis(); // \FlowHunt\Model\PositionMoverSegmentAxis
$filter_value = 'filter_value_example'; // string

try {
    $result = $apiInstance->getPositionMoverCrossing($start_date, $end_date, $comparison_start_date, $comparison_end_date, $workspace_id, $domain_id, $grain, $axis, $column_axis, $platform, $outcome, $position_threshold, $click_threshold, $page_type, $content_format, $content_angle, $keyword_contains, $url_contains, $country_limit, $filter_axis, $filter_value);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getPositionMoverCrossing: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **comparison_start_date** | **\DateTime**|  | |
| **comparison_end_date** | **\DateTime**|  | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **grain** | [**\FlowHunt\Model\PositionMoverGrain**](../Model/.md)|  | |
| **axis** | [**\FlowHunt\Model\PositionMoverSegmentAxis**](../Model/.md)|  | |
| **column_axis** | [**\FlowHunt\Model\PositionMoverSegmentAxis**](../Model/.md)|  | |
| **platform** | **string**|  | [optional] |
| **outcome** | **string**|  | [optional] |
| **position_threshold** | **float**|  | [optional] [default to 1.0] |
| **click_threshold** | **float**|  | [optional] [default to 0.0] |
| **page_type** | **string**|  | [optional] |
| **content_format** | **string**|  | [optional] |
| **content_angle** | **string**|  | [optional] |
| **keyword_contains** | **string**|  | [optional] |
| **url_contains** | **string**|  | [optional] |
| **country_limit** | **int**|  | [optional] [default to 10] |
| **filter_axis** | [**\FlowHunt\Model\PositionMoverSegmentAxis**](../Model/.md)|  | [optional] |
| **filter_value** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\PositionMoverCrossingResponse**](../Model/PositionMoverCrossingResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPositionMoverDailyCounts()`

```php
getPositionMoverDailyCounts($start_date, $end_date, $workspace_id, $domain_id, $grain, $comparison_start_date, $comparison_end_date, $platform, $outcome, $position_threshold, $click_threshold, $page_type, $content_format, $content_angle, $keyword_contains, $url_contains): \FlowHunt\Model\PositionMoverDailyCountsResponse
```

Get Position Mover Daily Counts

Return day-over-day gained and lost counts at the requested grain.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$grain = new \FlowHunt\Model\\FlowHunt\Model\PositionMoverGrain(); // \FlowHunt\Model\PositionMoverGrain
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$platform = 'platform_example'; // string
$outcome = 'outcome_example'; // string
$position_threshold = 1.0; // float
$click_threshold = 0.0; // float
$page_type = 'page_type_example'; // string
$content_format = 'content_format_example'; // string
$content_angle = 'content_angle_example'; // string
$keyword_contains = 'keyword_contains_example'; // string
$url_contains = 'url_contains_example'; // string

try {
    $result = $apiInstance->getPositionMoverDailyCounts($start_date, $end_date, $workspace_id, $domain_id, $grain, $comparison_start_date, $comparison_end_date, $platform, $outcome, $position_threshold, $click_threshold, $page_type, $content_format, $content_angle, $keyword_contains, $url_contains);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getPositionMoverDailyCounts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **grain** | [**\FlowHunt\Model\PositionMoverGrain**](../Model/.md)|  | |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **platform** | **string**|  | [optional] |
| **outcome** | **string**|  | [optional] |
| **position_threshold** | **float**|  | [optional] [default to 1.0] |
| **click_threshold** | **float**|  | [optional] [default to 0.0] |
| **page_type** | **string**|  | [optional] |
| **content_format** | **string**|  | [optional] |
| **content_angle** | **string**|  | [optional] |
| **keyword_contains** | **string**|  | [optional] |
| **url_contains** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\PositionMoverDailyCountsResponse**](../Model/PositionMoverDailyCountsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPositionMoverSegments()`

```php
getPositionMoverSegments($start_date, $end_date, $comparison_start_date, $comparison_end_date, $workspace_id, $domain_id, $grain, $axis, $platform, $outcome, $position_threshold, $click_threshold, $page_type, $content_format, $content_angle, $keyword_contains, $url_contains, $country_limit, $filter_axis, $filter_value): \FlowHunt\Model\PositionMoverSegmentsResponse
```

Get Position Mover Segments

Return one-axis mover aggregates at the requested entity grain.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$grain = new \FlowHunt\Model\\FlowHunt\Model\PositionMoverGrain(); // \FlowHunt\Model\PositionMoverGrain
$axis = new \FlowHunt\Model\\FlowHunt\Model\PositionMoverSegmentAxis(); // \FlowHunt\Model\PositionMoverSegmentAxis
$platform = 'platform_example'; // string
$outcome = 'outcome_example'; // string
$position_threshold = 1.0; // float
$click_threshold = 0.0; // float
$page_type = 'page_type_example'; // string
$content_format = 'content_format_example'; // string
$content_angle = 'content_angle_example'; // string
$keyword_contains = 'keyword_contains_example'; // string
$url_contains = 'url_contains_example'; // string
$country_limit = 10; // int
$filter_axis = new \FlowHunt\Model\\FlowHunt\Model\PositionMoverSegmentAxis(); // \FlowHunt\Model\PositionMoverSegmentAxis
$filter_value = 'filter_value_example'; // string

try {
    $result = $apiInstance->getPositionMoverSegments($start_date, $end_date, $comparison_start_date, $comparison_end_date, $workspace_id, $domain_id, $grain, $axis, $platform, $outcome, $position_threshold, $click_threshold, $page_type, $content_format, $content_angle, $keyword_contains, $url_contains, $country_limit, $filter_axis, $filter_value);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getPositionMoverSegments: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **comparison_start_date** | **\DateTime**|  | |
| **comparison_end_date** | **\DateTime**|  | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **grain** | [**\FlowHunt\Model\PositionMoverGrain**](../Model/.md)|  | |
| **axis** | [**\FlowHunt\Model\PositionMoverSegmentAxis**](../Model/.md)|  | |
| **platform** | **string**|  | [optional] |
| **outcome** | **string**|  | [optional] |
| **position_threshold** | **float**|  | [optional] [default to 1.0] |
| **click_threshold** | **float**|  | [optional] [default to 0.0] |
| **page_type** | **string**|  | [optional] |
| **content_format** | **string**|  | [optional] |
| **content_angle** | **string**|  | [optional] |
| **keyword_contains** | **string**|  | [optional] |
| **url_contains** | **string**|  | [optional] |
| **country_limit** | **int**|  | [optional] [default to 10] |
| **filter_axis** | [**\FlowHunt\Model\PositionMoverSegmentAxis**](../Model/.md)|  | [optional] |
| **filter_value** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\PositionMoverSegmentsResponse**](../Model/PositionMoverSegmentsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPositionMovers()`

```php
getPositionMovers($start_date, $end_date, $comparison_start_date, $comparison_end_date, $workspace_id, $domain_id, $grain, $platform, $outcome, $position_threshold, $click_threshold, $page_type, $content_format, $content_angle, $keyword_contains, $url_contains, $country_limit, $filter_axis, $filter_value, $reason, $offset, $limit): \FlowHunt\Model\PositionMoversResponse
```

Get Position Movers

Return organic position changes at the requested entity grain.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$grain = new \FlowHunt\Model\\FlowHunt\Model\PositionMoverGrain(); // \FlowHunt\Model\PositionMoverGrain
$platform = 'platform_example'; // string
$outcome = 'outcome_example'; // string
$position_threshold = 1.0; // float
$click_threshold = 0.0; // float
$page_type = 'page_type_example'; // string
$content_format = 'content_format_example'; // string
$content_angle = 'content_angle_example'; // string
$keyword_contains = 'keyword_contains_example'; // string
$url_contains = 'url_contains_example'; // string
$country_limit = 10; // int
$filter_axis = new \FlowHunt\Model\\FlowHunt\Model\PositionMoverSegmentAxis(); // \FlowHunt\Model\PositionMoverSegmentAxis
$filter_value = 'filter_value_example'; // string
$reason = new \FlowHunt\Model\\FlowHunt\Model\MoveReason(); // \FlowHunt\Model\MoveReason
$offset = 0; // int
$limit = 5000; // int

try {
    $result = $apiInstance->getPositionMovers($start_date, $end_date, $comparison_start_date, $comparison_end_date, $workspace_id, $domain_id, $grain, $platform, $outcome, $position_threshold, $click_threshold, $page_type, $content_format, $content_angle, $keyword_contains, $url_contains, $country_limit, $filter_axis, $filter_value, $reason, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getPositionMovers: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **comparison_start_date** | **\DateTime**|  | |
| **comparison_end_date** | **\DateTime**|  | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **grain** | [**\FlowHunt\Model\PositionMoverGrain**](../Model/.md)|  | |
| **platform** | **string**|  | [optional] |
| **outcome** | **string**|  | [optional] |
| **position_threshold** | **float**|  | [optional] [default to 1.0] |
| **click_threshold** | **float**|  | [optional] [default to 0.0] |
| **page_type** | **string**|  | [optional] |
| **content_format** | **string**|  | [optional] |
| **content_angle** | **string**|  | [optional] |
| **keyword_contains** | **string**|  | [optional] |
| **url_contains** | **string**|  | [optional] |
| **country_limit** | **int**|  | [optional] [default to 10] |
| **filter_axis** | [**\FlowHunt\Model\PositionMoverSegmentAxis**](../Model/.md)|  | [optional] |
| **filter_value** | **string**|  | [optional] |
| **reason** | [**\FlowHunt\Model\MoveReason**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 5000] |

### Return type

[**\FlowHunt\Model\PositionMoversResponse**](../Model/PositionMoversResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getQuadrant()`

```php
getQuadrant($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $scope, $visibility_axis, $demand_split, $visibility_split, $limit): \FlowHunt\Model\AmICitedQuadrantResponse
```

Get Quadrant

Return one altitude's opportunity quadrant: demand against visibility.  One response shape for every altitude — keyword and page today, cluster with #7667 — because the four boxes mean the same thing at each. The split defaults to the medians of the returned set and is suppressed entirely below ``min_points_for_split``, where a median is one row away from moving.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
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
$scope = new \FlowHunt\Model\\FlowHunt\Model\QuadrantScope(); // \FlowHunt\Model\QuadrantScope
$visibility_axis = new \FlowHunt\Model\\FlowHunt\Model\QuadrantVisibilityAxis(); // \FlowHunt\Model\QuadrantVisibilityAxis
$demand_split = 3.4; // float
$visibility_split = 3.4; // float
$limit = 500; // int

try {
    $result = $apiInstance->getQuadrant($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $scope, $visibility_axis, $demand_split, $visibility_split, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getQuadrant: ', $e->getMessage(), PHP_EOL;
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
| **scope** | [**\FlowHunt\Model\QuadrantScope**](../Model/.md)|  | [optional] |
| **visibility_axis** | [**\FlowHunt\Model\QuadrantVisibilityAxis**](../Model/.md)|  | [optional] |
| **demand_split** | **float**|  | [optional] |
| **visibility_split** | **float**|  | [optional] |
| **limit** | **int**|  | [optional] [default to 500] |

### Return type

[**\FlowHunt\Model\AmICitedQuadrantResponse**](../Model/AmICitedQuadrantResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getQueryCoverage()`

```php
getQueryCoverage($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $directory, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\AmICitedQueryCoverageResponse
```

Get Query Coverage

Return each page's real clicks and the share a query can be named for.  Search Console drops a row entirely when too few people searched its query, so every query-level report describes only part of a site's traffic. This lists the pages by how little of theirs can be named, blindest first, with the window's per-engine totals beside them. A window that predates the site pass reports its coverage as unknown rather than as complete.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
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
$directory = 'directory_example'; // string
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\QueryCoverageSort(); // \FlowHunt\Model\QueryCoverageSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getQueryCoverage($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $directory, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getQueryCoverage: ', $e->getMessage(), PHP_EOL;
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
| **directory** | **string**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\QueryCoverageSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AmICitedQueryCoverageResponse**](../Model/AmICitedQueryCoverageResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getQueryCoverageSummary()`

```php
getQueryCoverageSummary($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date): \FlowHunt\Model\AmICitedQueryCoverageSummaryResponse
```

Get Query Coverage Summary

Return the window's coverage ratios per engine, and nothing else.  What a report header needs to state one sentence beside a query list, so rendering the caveat does not pay for the page table underneath it.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive

try {
    $result = $apiInstance->getQueryCoverageSummary($start_date, $end_date, $workspace_id, $domain_id, $comparison_start_date, $comparison_end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getQueryCoverageSummary: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedQueryCoverageSummaryResponse**](../Model/AmICitedQueryCoverageSummaryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getShareOfSearch()`

```php
getShareOfSearch($workspace_id, $domain_id, $start_date, $end_date, $filter): \FlowHunt\Model\AmICitedShareOfSearchResponse
```

Get Share Of Search

Return daily paid and organic traffic series for connected platforms.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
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

try {
    $result = $apiInstance->getShareOfSearch($workspace_id, $domain_id, $start_date, $end_date, $filter);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getShareOfSearch: ', $e->getMessage(), PHP_EOL;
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

### Return type

[**\FlowHunt\Model\AmICitedShareOfSearchResponse**](../Model/AmICitedShareOfSearchResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteOperators()`

```php
getSiteOperators($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $limit): \FlowHunt\Model\AmICitedSiteOperatorsResponse
```

Get Site Operators

Return the domains this domain's ``site:`` searches name.  Both polarities in one list: ``include`` for a search scoped to a domain, ``exclude`` for one that suppressed it. ``truncated`` says when the read's own cap cut the searches the counts were computed from.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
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
$limit = 500; // int

try {
    $result = $apiInstance->getSiteOperators($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getSiteOperators: ', $e->getMessage(), PHP_EOL;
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
| **limit** | **int**|  | [optional] [default to 500] |

### Return type

[**\FlowHunt\Model\AmICitedSiteOperatorsResponse**](../Model/AmICitedSiteOperatorsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getStrikingDistance()`

```php
getStrikingDistance($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $position_min, $position_max, $min_impressions, $target_position, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\AmICitedStrikingDistanceResponse
```

Get Striking Distance

Return one page of pages that own queries sitting in striking distance.  Queries in the requested position band with meaningful impressions, grouped by the page they were reported against, ordered by what a single piece of work on that page would return. Read at the keyword-and-page grain only — the response says so — because no other aggregation says which page owns a query.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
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
$position_min = 4.0; // float
$position_max = 15.0; // float
$min_impressions = 100; // int
$target_position = 3.0; // float
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\StrikingDistanceSort(); // \FlowHunt\Model\StrikingDistanceSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getStrikingDistance($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $position_min, $position_max, $min_impressions, $target_position, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getStrikingDistance: ', $e->getMessage(), PHP_EOL;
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
| **position_min** | **float**|  | [optional] [default to 4.0] |
| **position_max** | **float**|  | [optional] [default to 15.0] |
| **min_impressions** | **int**|  | [optional] [default to 100] |
| **target_position** | **float**|  | [optional] [default to 3.0] |
| **sort_by** | [**\FlowHunt\Model\StrikingDistanceSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AmICitedStrikingDistanceResponse**](../Model/AmICitedStrikingDistanceResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getTrafficSeries()`

```php
getTrafficSeries($workspace_id, $domain_id, $start_date, $end_date, $filter, $scope_type, $scope_value, $scope_values): \FlowHunt\Model\AmICitedTrafficSeriesResponse
```

Get Traffic Series

Return a window of daily organic and paid search traffic.  Domain reads sum every keyword; narrower annotation scopes aggregate only matching pages. Either side is empty when its platform is not connected -- an absence, never a window of zeroes.  Stacked `filter=field:op:value` conditions narrow the marts that carry the column, so a chart drawn above a filtered table answers the same question it does. Which fields are legal, and why the metrics are not among them, is `AmICitedTrafficSeriesQuery`.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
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
$scope_type = new \FlowHunt\Model\\FlowHunt\Model\AnnotationScopeType(); // \FlowHunt\Model\AnnotationScopeType
$scope_value = 'scope_value_example'; // string
$scope_values = array('scope_values_example'); // string[] | Several page URLs read in one call, each answered separately in `scopes`. Needs `scope_type=url` and no `scope_value`.

try {
    $result = $apiInstance->getTrafficSeries($workspace_id, $domain_id, $start_date, $end_date, $filter, $scope_type, $scope_value, $scope_values);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getTrafficSeries: ', $e->getMessage(), PHP_EOL;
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
| **scope_type** | [**\FlowHunt\Model\AnnotationScopeType**](../Model/.md)|  | [optional] |
| **scope_value** | **string**|  | [optional] |
| **scope_values** | [**string[]**](../Model/string.md)| Several page URLs read in one call, each answered separately in &#x60;scopes&#x60;. Needs &#x60;scope_type&#x3D;url&#x60; and no &#x60;scope_value&#x60;. | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedTrafficSeriesResponse**](../Model/AmICitedTrafficSeriesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getTrafficSources()`

```php
getTrafficSources($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $country, $device): \FlowHunt\Model\AmICitedTrafficSourcesResponse
```

Get Traffic Sources

Return the daily clicks and impressions each source sent.  One series per source that reported anything: each Search Console surface, Bing Webmaster Tools, and every connected ad platform. A source with no rows is absent rather than drawn at zero, because the two mean different things and only one of them is about traffic.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$country = 'country_example'; // string
$device = 'device_example'; // string

try {
    $result = $apiInstance->getTrafficSources($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $country, $device);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getTrafficSources: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **country** | **string**|  | [optional] |
| **device** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedTrafficSourcesResponse**](../Model/AmICitedTrafficSourcesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getUnifiedPages()`

```php
getUnifiedPages($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\AmICitedUnifiedPagesResponse
```

Get Unified Pages

Return one page of cross-channel organic and paid landing-page metrics.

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


$apiInstance = new FlowHunt\Api\AmICitedReportsApi(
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
$sort_by = 'organic_clicks'; // string
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getUnifiedPages($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedReportsApi->getUnifiedPages: ', $e->getMessage(), PHP_EOL;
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
| **sort_by** | **string**|  | [optional] [default to &#39;organic_clicks&#39;] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AmICitedUnifiedPagesResponse**](../Model/AmICitedUnifiedPagesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
