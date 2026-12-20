# FlowHunt\AmICitedAnalyticsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**compareUrlCitationAnalysis()**](AmICitedAnalyticsApi.md#compareUrlCitationAnalysis) | **POST** /v2/amicited/analytics/prompt-citation-analysis/compare | Compare Url Citation Analysis |
| [**getCitationsTimeseries()**](AmICitedAnalyticsApi.md#getCitationsTimeseries) | **GET** /v2/amicited/analytics/citations-timeseries | Get Citations Timeseries |
| [**getDashboardMetrics()**](AmICitedAnalyticsApi.md#getDashboardMetrics) | **GET** /v2/amicited/analytics/dashboard-metrics | Get Dashboard Metrics |
| [**getDomainSemanticMap()**](AmICitedAnalyticsApi.md#getDomainSemanticMap) | **GET** /v2/amicited/analytics/domain-semantic-map | Get Domain Semantic Map |
| [**getDomainSemanticMapStatus()**](AmICitedAnalyticsApi.md#getDomainSemanticMapStatus) | **GET** /v2/amicited/analytics/domain-semantic-map/status | Get Domain Semantic Map Status |
| [**getObservedAds()**](AmICitedAnalyticsApi.md#getObservedAds) | **GET** /v2/amicited/analytics/observed-ads | Get Observed Ads |
| [**getPromptCitationAnalysis()**](AmICitedAnalyticsApi.md#getPromptCitationAnalysis) | **GET** /v2/amicited/analytics/prompt-citation-analysis | Get Prompt Citation Analysis |
| [**getPromptCitationReport()**](AmICitedAnalyticsApi.md#getPromptCitationReport) | **GET** /v2/amicited/analytics/prompt-citation-analysis/report | Get Prompt Citation Report |
| [**getPromptCitedPageChanges()**](AmICitedAnalyticsApi.md#getPromptCitedPageChanges) | **GET** /v2/amicited/analytics/prompt-cited-page-changes | Get Prompt Cited Page Changes |
| [**getPromptDetail()**](AmICitedAnalyticsApi.md#getPromptDetail) | **GET** /v2/amicited/analytics/prompt-detail | Get Prompt Detail |
| [**getPromptResponseHistory()**](AmICitedAnalyticsApi.md#getPromptResponseHistory) | **GET** /v2/amicited/analytics/prompt-response-history | Get Prompt Response History |
| [**getPromptSemanticMap()**](AmICitedAnalyticsApi.md#getPromptSemanticMap) | **GET** /v2/amicited/analytics/prompt-semantic-map | Get Prompt Semantic Map |
| [**getPromptSemanticMapStatus()**](AmICitedAnalyticsApi.md#getPromptSemanticMapStatus) | **GET** /v2/amicited/analytics/prompt-semantic-map/status | Get Prompt Semantic Map Status |
| [**getPromptsMetrics()**](AmICitedAnalyticsApi.md#getPromptsMetrics) | **GET** /v2/amicited/analytics/prompts-metrics | Get Prompts Metrics |
| [**getSetupStatus()**](AmICitedAnalyticsApi.md#getSetupStatus) | **GET** /v2/amicited/analytics/setup-status | Get Setup Status |
| [**getShoppingMetrics()**](AmICitedAnalyticsApi.md#getShoppingMetrics) | **GET** /v2/amicited/analytics/shopping | Get Shopping Metrics |
| [**getSourceDetail()**](AmICitedAnalyticsApi.md#getSourceDetail) | **GET** /v2/amicited/analytics/source-detail | Get Source Detail |
| [**getSourceGroups()**](AmICitedAnalyticsApi.md#getSourceGroups) | **GET** /v2/amicited/analytics/sources-metrics/groups | Get Source Groups |
| [**getSourceUrls()**](AmICitedAnalyticsApi.md#getSourceUrls) | **GET** /v2/amicited/analytics/sources-metrics/urls | Get Source Urls |
| [**getSourcesMetrics()**](AmICitedAnalyticsApi.md#getSourcesMetrics) | **GET** /v2/amicited/analytics/sources-metrics | Get Sources Metrics |
| [**listPromptCitationReports()**](AmICitedAnalyticsApi.md#listPromptCitationReports) | **GET** /v2/amicited/analytics/prompt-citation-analysis/reports | List Prompt Citation Reports |
| [**regenerateDomainSemanticMap()**](AmICitedAnalyticsApi.md#regenerateDomainSemanticMap) | **POST** /v2/amicited/analytics/domain-semantic-map/regenerate | Regenerate Domain Semantic Map |
| [**regeneratePromptSemanticMap()**](AmICitedAnalyticsApi.md#regeneratePromptSemanticMap) | **POST** /v2/amicited/analytics/prompt-semantic-map/regenerate | Regenerate Prompt Semantic Map |


## `compareUrlCitationAnalysis()`

```php
compareUrlCitationAnalysis($compare_url_request): \FlowHunt\Model\CompareUrlResponse
```

Compare Url Citation Analysis

Crawl + embed an arbitrary URL and compare it to a prompt's cited cloud (#6431, Deliverable B — the standalone \"Compare any URL\" report).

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$compare_url_request = new \FlowHunt\Model\CompareUrlRequest(); // \FlowHunt\Model\CompareUrlRequest

try {
    $result = $apiInstance->compareUrlCitationAnalysis($compare_url_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->compareUrlCitationAnalysis: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **compare_url_request** | [**\FlowHunt\Model\CompareUrlRequest**](../Model/CompareUrlRequest.md)|  | |

### Return type

[**\FlowHunt\Model\CompareUrlResponse**](../Model/CompareUrlResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCitationsTimeseries()`

```php
getCitationsTimeseries($workspace_id, $domain_id, $days, $start_date, $end_date, $top_n, $provider, $country, $tag_id): \FlowHunt\Model\AmICitedCitationsTimeseriesResponse
```

Get Citations Timeseries

Per-day citation share for the brand-domain + top-N other cited sources.  This is the data feed for the \"visibility-over-time\" chart on the dashboard. We use citation share as a visibility proxy because FlowHunt doesn't ingest scraped AI responses with brand-mention extraction (the way ai-tracker does via Elasticsearch); citations are the most faithful signal we have in ``amicited_sources``.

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain
$days = 30; // int | Window size ending today (UTC).
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of a custom range (UTC). With end_date, overrides days.
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of a custom range, inclusive (UTC).
$top_n = 5; // int | How many of the top-cited source domains to include alongside the brand's own domain.
$provider = 'provider_example'; // string | Any of 1–32 comma-separated provider slugs.
$country = 'country_example'; // string | Restrict results to a single tracking country (ISO alpha-2, e.g. 'US', 'DE'). Omit for all countries.
$tag_id = 'tag_id_example'; // string | Any of 1–100 comma-separated tag UUIDs.

try {
    $result = $apiInstance->getCitationsTimeseries($workspace_id, $domain_id, $days, $start_date, $end_date, $top_n, $provider, $country, $tag_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getCitationsTimeseries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain | |
| **days** | **int**| Window size ending today (UTC). | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day of a custom range (UTC). With end_date, overrides days. | [optional] |
| **end_date** | **\DateTime**| Last day of a custom range, inclusive (UTC). | [optional] |
| **top_n** | **int**| How many of the top-cited source domains to include alongside the brand&#39;s own domain. | [optional] [default to 5] |
| **provider** | **string**| Any of 1–32 comma-separated provider slugs. | [optional] |
| **country** | **string**| Restrict results to a single tracking country (ISO alpha-2, e.g. &#39;US&#39;, &#39;DE&#39;). Omit for all countries. | [optional] |
| **tag_id** | **string**| Any of 1–100 comma-separated tag UUIDs. | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedCitationsTimeseriesResponse**](../Model/AmICitedCitationsTimeseriesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getDashboardMetrics()`

```php
getDashboardMetrics($workspace_id, $domain_id, $days, $start_date, $end_date, $recent_limit, $provider, $country, $tag_id): \FlowHunt\Model\AmICitedDashboardMetricsResponse
```

Get Dashboard Metrics

Full metric payload for the redesigned AmICited dashboard.  One round-trip returns every figure the dashboard renders, all computed from real data (Elasticsearch citations + Postgres prompts/response-usage): KPIs with period-over-period deltas, provider/platform breakdown, the citation-share-over-time series, top cited sources, competitor share of voice, a per-prompt panel, recent brand citations, and the 48h visibility ribbon. Sentiment is intentionally omitted (no text-level signal yet).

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain to summarise
$days = 30; // int | Window size ending today (UTC).
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of a custom range (UTC). With end_date, overrides days.
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of a custom range, inclusive (UTC).
$recent_limit = 8; // int
$provider = 'provider_example'; // string | Any of 1–32 comma-separated provider slugs.
$country = 'country_example'; // string | Restrict results to a single tracking country (ISO alpha-2, e.g. 'US', 'DE'). Omit for all countries.
$tag_id = 'tag_id_example'; // string | Any of 1–100 comma-separated tag UUIDs.

try {
    $result = $apiInstance->getDashboardMetrics($workspace_id, $domain_id, $days, $start_date, $end_date, $recent_limit, $provider, $country, $tag_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getDashboardMetrics: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain to summarise | |
| **days** | **int**| Window size ending today (UTC). | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day of a custom range (UTC). With end_date, overrides days. | [optional] |
| **end_date** | **\DateTime**| Last day of a custom range, inclusive (UTC). | [optional] |
| **recent_limit** | **int**|  | [optional] [default to 8] |
| **provider** | **string**| Any of 1–32 comma-separated provider slugs. | [optional] |
| **country** | **string**| Restrict results to a single tracking country (ISO alpha-2, e.g. &#39;US&#39;, &#39;DE&#39;). Omit for all countries. | [optional] |
| **tag_id** | **string**| Any of 1–100 comma-separated tag UUIDs. | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedDashboardMetricsResponse**](../Model/AmICitedDashboardMetricsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getDomainSemanticMap()`

```php
getDomainSemanticMap($workspace_id, $domain_id): \FlowHunt\Model\DomainSemanticMapResponse
```

Get Domain Semantic Map

Return the domain-wide 2D semantic map: clustered prompts, their fan-out queries, and cited page titles.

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain to map

try {
    $result = $apiInstance->getDomainSemanticMap($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getDomainSemanticMap: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain to map | |

### Return type

[**\FlowHunt\Model\DomainSemanticMapResponse**](../Model/DomainSemanticMapResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getDomainSemanticMapStatus()`

```php
getDomainSemanticMapStatus($workspace_id, $domain_id): \FlowHunt\Model\DomainSemanticMapStatusResponse
```

Get Domain Semantic Map Status

Return only the domain map's generation status (cheap poll, no points).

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain to map

try {
    $result = $apiInstance->getDomainSemanticMapStatus($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getDomainSemanticMapStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain to map | |

### Return type

[**\FlowHunt\Model\DomainSemanticMapStatusResponse**](../Model/DomainSemanticMapStatusResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getObservedAds()`

```php
getObservedAds($workspace_id, $domain_id, $days, $start_date, $end_date, $limit): \FlowHunt\Model\AmICitedObservedAdsResponse
```

Get Observed Ads

Sponsored placements competitors ran on this domain's tracked prompts.  Read from the ads stored with each scraped response (issue #7202), so it needs no ad-platform integration — this is what our own scrapes observed. Each occurrence carries the prompt it appeared on so the view can link back.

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain to report on
$days = 30; // int | Window size ending today (UTC).
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of a custom range (UTC). With end_date, overrides days.
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of a custom range, inclusive (UTC).
$limit = 200; // int | Max ad occurrences.

try {
    $result = $apiInstance->getObservedAds($workspace_id, $domain_id, $days, $start_date, $end_date, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getObservedAds: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain to report on | |
| **days** | **int**| Window size ending today (UTC). | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day of a custom range (UTC). With end_date, overrides days. | [optional] |
| **end_date** | **\DateTime**| Last day of a custom range, inclusive (UTC). | [optional] |
| **limit** | **int**| Max ad occurrences. | [optional] [default to 200] |

### Return type

[**\FlowHunt\Model\AmICitedObservedAdsResponse**](../Model/AmICitedObservedAdsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPromptCitationAnalysis()`

```php
getPromptCitationAnalysis($workspace_id, $domain_id, $prompt_id): \FlowHunt\Model\CitationAnalysisResponse
```

Get Prompt Citation Analysis

Semantic citation analysis of a prompt's cited sources (#6431, panel A).  Reads vectors already cached by the semantic-map pipeline; generate the prompt's semantic map first to warm them.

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain
$prompt_id = 'prompt_id_example'; // string | Prompt to analyze

try {
    $result = $apiInstance->getPromptCitationAnalysis($workspace_id, $domain_id, $prompt_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getPromptCitationAnalysis: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain | |
| **prompt_id** | **string**| Prompt to analyze | |

### Return type

[**\FlowHunt\Model\CitationAnalysisResponse**](../Model/CitationAnalysisResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPromptCitationReport()`

```php
getPromptCitationReport($workspace_id, $domain_id, $prompt_id, $url): \FlowHunt\Model\CompareUrlResponse
```

Get Prompt Citation Report

Load a previously stored Compare-any-URL report by its analyzed URL.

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain
$prompt_id = 'prompt_id_example'; // string | Prompt the report belongs to
$url = 'url_example'; // string | The analyzed URL to load the stored report for

try {
    $result = $apiInstance->getPromptCitationReport($workspace_id, $domain_id, $prompt_id, $url);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getPromptCitationReport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain | |
| **prompt_id** | **string**| Prompt the report belongs to | |
| **url** | **string**| The analyzed URL to load the stored report for | |

### Return type

[**\FlowHunt\Model\CompareUrlResponse**](../Model/CompareUrlResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPromptCitedPageChanges()`

```php
getPromptCitedPageChanges($workspace_id, $domain_id, $prompt_id, $days, $start_date, $end_date): \FlowHunt\Model\AmICitedCitedPageChangesResponse
```

Get Prompt Cited Page Changes

Content changes on the competitor pages AI answers cited for a prompt in the window, each between the two measurements that found it, with the page signals that moved most.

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain the prompt belongs to
$prompt_id = 'prompt_id_example'; // string | Prompt whose cited pages to read
$days = 30; // int | Window size ending today (UTC).
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of a custom range (UTC). With end_date, overrides days.
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of a custom range, inclusive (UTC).

try {
    $result = $apiInstance->getPromptCitedPageChanges($workspace_id, $domain_id, $prompt_id, $days, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getPromptCitedPageChanges: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain the prompt belongs to | |
| **prompt_id** | **string**| Prompt whose cited pages to read | |
| **days** | **int**| Window size ending today (UTC). | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day of a custom range (UTC). With end_date, overrides days. | [optional] |
| **end_date** | **\DateTime**| Last day of a custom range, inclusive (UTC). | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedCitedPageChangesResponse**](../Model/AmICitedCitedPageChangesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPromptDetail()`

```php
getPromptDetail($workspace_id, $domain_id, $prompt_id, $days, $start_date, $end_date): \FlowHunt\Model\AmICitedPromptDetailResponse
```

Get Prompt Detail

Per-prompt detail for the Prompts page detail view — the latest answer and cited sources per provider, the brand-mention ranking, a mentions-over-time trend, and headline totals (visibility, avg position, citations, engines). All from real ES data; sentiment is omitted.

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain the prompt belongs to
$prompt_id = 'prompt_id_example'; // string | Prompt to detail
$days = 30; // int | Window size ending today (UTC).
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of a custom range (UTC). With end_date, overrides days.
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of a custom range, inclusive (UTC).

try {
    $result = $apiInstance->getPromptDetail($workspace_id, $domain_id, $prompt_id, $days, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getPromptDetail: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain the prompt belongs to | |
| **prompt_id** | **string**| Prompt to detail | |
| **days** | **int**| Window size ending today (UTC). | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day of a custom range (UTC). With end_date, overrides days. | [optional] |
| **end_date** | **\DateTime**| Last day of a custom range, inclusive (UTC). | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedPromptDetailResponse**](../Model/AmICitedPromptDetailResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPromptResponseHistory()`

```php
getPromptResponseHistory($workspace_id, $domain_id, $prompt_id, $provider, $days, $start_date, $end_date): \FlowHunt\Model\AmICitedPromptResponseHistoryResponse
```

Get Prompt Response History

Browsable history of scraped AI answers for one (prompt, provider) over the last ``days``, newest first. Feeds the prompt-detail response panel's scrubbable timeline (issue #7002). ``GoogleSearch`` (raw SERP) is readable here but stays excluded from aggregate citation metrics upstream.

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain the prompt belongs to
$prompt_id = 'prompt_id_example'; // string | Prompt to detail
$provider = 'provider_example'; // string | AI engine whose answer history to browse (e.g. 'chatgpt', 'google_ai_overview', 'GoogleSearch').
$days = 30; // int | Window size ending today (UTC).
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of a custom range (UTC). With end_date, overrides days.
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of a custom range, inclusive (UTC).

try {
    $result = $apiInstance->getPromptResponseHistory($workspace_id, $domain_id, $prompt_id, $provider, $days, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getPromptResponseHistory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain the prompt belongs to | |
| **prompt_id** | **string**| Prompt to detail | |
| **provider** | **string**| AI engine whose answer history to browse (e.g. &#39;chatgpt&#39;, &#39;google_ai_overview&#39;, &#39;GoogleSearch&#39;). | |
| **days** | **int**| Window size ending today (UTC). | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day of a custom range (UTC). With end_date, overrides days. | [optional] |
| **end_date** | **\DateTime**| Last day of a custom range, inclusive (UTC). | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedPromptResponseHistoryResponse**](../Model/AmICitedPromptResponseHistoryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPromptSemanticMap()`

```php
getPromptSemanticMap($workspace_id, $domain_id, $prompt_id, $days, $start_date, $end_date): \FlowHunt\Model\SemanticMapResponse
```

Get Prompt Semantic Map

Return a prompt's generated semantic scatter map.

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain
$prompt_id = 'prompt_id_example'; // string | Prompt to map
$days = 30; // int | Window size ending today (UTC).
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day (UTC) of a custom range; needs end_date
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day (UTC) of a custom range of at most 3660 days; overrides days

try {
    $result = $apiInstance->getPromptSemanticMap($workspace_id, $domain_id, $prompt_id, $days, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getPromptSemanticMap: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain | |
| **prompt_id** | **string**| Prompt to map | |
| **days** | **int**| Window size ending today (UTC). | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day (UTC) of a custom range; needs end_date | [optional] |
| **end_date** | **\DateTime**| Last day (UTC) of a custom range of at most 3660 days; overrides days | [optional] |

### Return type

[**\FlowHunt\Model\SemanticMapResponse**](../Model/SemanticMapResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPromptSemanticMapStatus()`

```php
getPromptSemanticMapStatus($workspace_id, $domain_id, $prompt_id): \FlowHunt\Model\SemanticMapStatusResponse
```

Get Prompt Semantic Map Status

Return only a prompt map's generation status (cheap poll, no points).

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain
$prompt_id = 'prompt_id_example'; // string | Prompt to map

try {
    $result = $apiInstance->getPromptSemanticMapStatus($workspace_id, $domain_id, $prompt_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getPromptSemanticMapStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain | |
| **prompt_id** | **string**| Prompt to map | |

### Return type

[**\FlowHunt\Model\SemanticMapStatusResponse**](../Model/SemanticMapStatusResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPromptsMetrics()`

```php
getPromptsMetrics($workspace_id, $domain_id, $days, $start_date, $end_date, $provider, $country, $tag_id, $search, $limit, $offset, $status, $schedule, $collector, $article, $intent, $prompt_id): \FlowHunt\Model\AmICitedPromptsMetricsResponse
```

Get Prompts Metrics

Per-prompt metrics for the Prompts page — each tracked prompt's brand citations, share of voice, engines, runs and rank, plus header stats and the brand-voice share-of-voice list. All from real ES + PG data.  ``prompts`` is one page of ``limit`` rows at ``offset`` and ``total`` counts every prompt the filters match. ``stats`` and ``sov`` describe the whole query rather than the page: they ignore ``status`` / ``schedule`` / ``article`` / ``intent``, and they come back with the first page only, so both are null whenever ``offset`` is above zero.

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain to summarise
$days = 30; // int | Window size ending today (UTC).
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of a custom range (UTC). With end_date, overrides days.
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of a custom range, inclusive (UTC).
$provider = 'provider_example'; // string | Any of 1–32 comma-separated provider slugs.
$country = 'country_example'; // string | Restrict results to a single tracking country (ISO alpha-2, e.g. 'US', 'DE'). Omit for all countries.
$tag_id = 'tag_id_example'; // string | Any of 1–100 comma-separated tag UUIDs.
$search = 'search_example'; // string | Case-insensitive substring match on the prompt text. Omit or empty for no text filter. Stacks with the other filters.
$limit = 500; // int | How many prompt rows to return. Defaults to the whole set.
$offset = 0; // int | Row offset the page starts at.
$status = 'status_example'; // string | Restrict the returned rows to one citation outcome ('cited', 'missing') or scrape-lifecycle state ('processing', 'failed'). Omit for all. Does not affect the header stats.
$schedule = new \FlowHunt\Model\\FlowHunt\Model\AmICitedPromptSchedule(); // \FlowHunt\Model\AmICitedPromptSchedule | Restrict the returned rows to one scan cadence (e.g. 'daily'). Omit for all cadences.
$collector = 'collector_example'; // string | Only prompts AmICited Desktop checks ('desktop') or the cloud checks ('cloud'). Omit for both. On prompts-metrics it narrows the rows, not the header stats.
$article = 'article_example'; // string | Restrict the returned rows to the prompts that have already produced an article ('with') or have not produced one yet ('without'). Omit for both. Does not affect the header stats.
$intent = 'intent_example'; // string | Restrict the returned rows to the prompts whose search intent is this one. A prompt nothing has labelled yet is excluded by any intent. Omit for every prompt. Does not affect the header stats.
$prompt_id = array('prompt_id_example'); // string[] | Restrict the returned rows to these prompts (repeat the parameter for several). Omit for every prompt. Does not affect the header stats.

try {
    $result = $apiInstance->getPromptsMetrics($workspace_id, $domain_id, $days, $start_date, $end_date, $provider, $country, $tag_id, $search, $limit, $offset, $status, $schedule, $collector, $article, $intent, $prompt_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getPromptsMetrics: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain to summarise | |
| **days** | **int**| Window size ending today (UTC). | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day of a custom range (UTC). With end_date, overrides days. | [optional] |
| **end_date** | **\DateTime**| Last day of a custom range, inclusive (UTC). | [optional] |
| **provider** | **string**| Any of 1–32 comma-separated provider slugs. | [optional] |
| **country** | **string**| Restrict results to a single tracking country (ISO alpha-2, e.g. &#39;US&#39;, &#39;DE&#39;). Omit for all countries. | [optional] |
| **tag_id** | **string**| Any of 1–100 comma-separated tag UUIDs. | [optional] |
| **search** | **string**| Case-insensitive substring match on the prompt text. Omit or empty for no text filter. Stacks with the other filters. | [optional] |
| **limit** | **int**| How many prompt rows to return. Defaults to the whole set. | [optional] [default to 500] |
| **offset** | **int**| Row offset the page starts at. | [optional] [default to 0] |
| **status** | **string**| Restrict the returned rows to one citation outcome (&#39;cited&#39;, &#39;missing&#39;) or scrape-lifecycle state (&#39;processing&#39;, &#39;failed&#39;). Omit for all. Does not affect the header stats. | [optional] |
| **schedule** | [**\FlowHunt\Model\AmICitedPromptSchedule**](../Model/.md)| Restrict the returned rows to one scan cadence (e.g. &#39;daily&#39;). Omit for all cadences. | [optional] |
| **collector** | **string**| Only prompts AmICited Desktop checks (&#39;desktop&#39;) or the cloud checks (&#39;cloud&#39;). Omit for both. On prompts-metrics it narrows the rows, not the header stats. | [optional] |
| **article** | **string**| Restrict the returned rows to the prompts that have already produced an article (&#39;with&#39;) or have not produced one yet (&#39;without&#39;). Omit for both. Does not affect the header stats. | [optional] |
| **intent** | **string**| Restrict the returned rows to the prompts whose search intent is this one. A prompt nothing has labelled yet is excluded by any intent. Omit for every prompt. Does not affect the header stats. | [optional] |
| **prompt_id** | [**string[]**](../Model/string.md)| Restrict the returned rows to these prompts (repeat the parameter for several). Omit for every prompt. Does not affect the header stats. | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedPromptsMetricsResponse**](../Model/AmICitedPromptsMetricsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSetupStatus()`

```php
getSetupStatus($workspace_id, $domain_id): \FlowHunt\Model\AmICitedSetupStatusResponse
```

Get Setup Status

First-run \"account setup\" state for the workspace's AmICited section.  A cheap poll (one ES existence check + at most two PG counts) the frontend gate uses to show a setup animation for a first-time user until their very first AI response lands, then unlock the AmICited dashboard.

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain to report on; omit before a domain exists

try {
    $result = $apiInstance->getSetupStatus($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getSetupStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain to report on; omit before a domain exists | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedSetupStatusResponse**](../Model/AmICitedSetupStatusResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getShoppingMetrics()`

```php
getShoppingMetrics($workspace_id, $domain_id, $days, $start_date, $end_date, $provider, $country, $tag_id, $placement): \FlowHunt\Model\AmICitedShoppingMetricsResponse
```

Get Shopping Metrics

The Shopping report: the product cards ChatGPT and Google showed for the domain's tracked prompts, as headline counts against the previous window, cards per day by channel, and the most shown products and sellers.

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain to report on
$days = 30; // int | Window size ending today (UTC).
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of a custom range (UTC). With end_date, overrides days.
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of a custom range, inclusive (UTC).
$provider = 'provider_example'; // string | Any of 1–32 comma-separated provider slugs.
$country = 'country_example'; // string | Restrict results to a single tracking country (ISO alpha-2, e.g. 'US', 'DE'). Omit for all countries.
$tag_id = 'tag_id_example'; // string | Any of 1–100 comma-separated tag UUIDs.
$placement = new \FlowHunt\Model\\FlowHunt\Model\ShoppingPlacement(); // \FlowHunt\Model\ShoppingPlacement | 'free' for ChatGPT's product cards and Google's free listings, 'ads' for Google Shopping ads. Omit for both.

try {
    $result = $apiInstance->getShoppingMetrics($workspace_id, $domain_id, $days, $start_date, $end_date, $provider, $country, $tag_id, $placement);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getShoppingMetrics: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain to report on | |
| **days** | **int**| Window size ending today (UTC). | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day of a custom range (UTC). With end_date, overrides days. | [optional] |
| **end_date** | **\DateTime**| Last day of a custom range, inclusive (UTC). | [optional] |
| **provider** | **string**| Any of 1–32 comma-separated provider slugs. | [optional] |
| **country** | **string**| Restrict results to a single tracking country (ISO alpha-2, e.g. &#39;US&#39;, &#39;DE&#39;). Omit for all countries. | [optional] |
| **tag_id** | **string**| Any of 1–100 comma-separated tag UUIDs. | [optional] |
| **placement** | [**\FlowHunt\Model\ShoppingPlacement**](../Model/.md)| &#39;free&#39; for ChatGPT&#39;s product cards and Google&#39;s free listings, &#39;ads&#39; for Google Shopping ads. Omit for both. | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedShoppingMetricsResponse**](../Model/AmICitedShoppingMetricsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSourceDetail()`

```php
getSourceDetail($workspace_id, $domain_id, $host, $days, $start_date, $end_date, $provider, $country, $tag_id): \FlowHunt\Model\AmICitedSourceDetailResponse
```

Get Source Detail

Drill-down for one cited host (the Sources drawer): its top cited pages and the individual AI responses that cited it, each resolved back to the prompt it answered.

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain the host was cited for
$host = 'host_example'; // string | Cited host
$days = 30; // int | Window size ending today (UTC).
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of a custom range (UTC). With end_date, overrides days.
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of a custom range, inclusive (UTC).
$provider = 'provider_example'; // string | Any of 1–32 comma-separated provider slugs.
$country = 'country_example'; // string | Restrict results to a single tracking country (ISO alpha-2, e.g. 'US', 'DE'). Omit for all countries.
$tag_id = 'tag_id_example'; // string | Any of 1–100 comma-separated tag UUIDs.

try {
    $result = $apiInstance->getSourceDetail($workspace_id, $domain_id, $host, $days, $start_date, $end_date, $provider, $country, $tag_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getSourceDetail: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain the host was cited for | |
| **host** | **string**| Cited host | |
| **days** | **int**| Window size ending today (UTC). | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day of a custom range (UTC). With end_date, overrides days. | [optional] |
| **end_date** | **\DateTime**| Last day of a custom range, inclusive (UTC). | [optional] |
| **provider** | **string**| Any of 1–32 comma-separated provider slugs. | [optional] |
| **country** | **string**| Restrict results to a single tracking country (ISO alpha-2, e.g. &#39;US&#39;, &#39;DE&#39;). Omit for all countries. | [optional] |
| **tag_id** | **string**| Any of 1–100 comma-separated tag UUIDs. | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedSourceDetailResponse**](../Model/AmICitedSourceDetailResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSourceGroups()`

```php
getSourceGroups($workspace_id, $domain_id, $days, $start_date, $end_date, $provider, $country, $tag_id, $segment, $url_query, $group_by, $limit, $offset): \FlowHunt\Model\AmICitedSourceGroupsResponse
```

Get Source Groups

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain to summarise
$days = 30; // int | Window size ending today (UTC).
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of a custom range (UTC). With end_date, overrides days.
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of a custom range, inclusive (UTC).
$provider = 'provider_example'; // string | Any of 1–32 comma-separated provider slugs.
$country = 'country_example'; // string | Restrict the rows to a single tracking country.
$tag_id = 'tag_id_example'; // string | Any of 1–100 comma-separated tag UUIDs.
$segment = new \FlowHunt\Model\\FlowHunt\Model\CitationSegment(); // \FlowHunt\Model\CitationSegment | Narrow to one slice of the cited sources.
$url_query = 'url_query_example'; // string | Keep only cited URLs containing this text (case-insensitive).
$group_by = 'domain'; // string
$limit = 25; // int | How many groups to return.
$offset = 0; // int | Row offset the page starts at.

try {
    $result = $apiInstance->getSourceGroups($workspace_id, $domain_id, $days, $start_date, $end_date, $provider, $country, $tag_id, $segment, $url_query, $group_by, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getSourceGroups: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain to summarise | |
| **days** | **int**| Window size ending today (UTC). | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day of a custom range (UTC). With end_date, overrides days. | [optional] |
| **end_date** | **\DateTime**| Last day of a custom range, inclusive (UTC). | [optional] |
| **provider** | **string**| Any of 1–32 comma-separated provider slugs. | [optional] |
| **country** | **string**| Restrict the rows to a single tracking country. | [optional] |
| **tag_id** | **string**| Any of 1–100 comma-separated tag UUIDs. | [optional] |
| **segment** | [**\FlowHunt\Model\CitationSegment**](../Model/.md)| Narrow to one slice of the cited sources. | [optional] |
| **url_query** | **string**| Keep only cited URLs containing this text (case-insensitive). | [optional] |
| **group_by** | **string**|  | [optional] [default to &#39;domain&#39;] |
| **limit** | **int**| How many groups to return. | [optional] [default to 25] |
| **offset** | **int**| Row offset the page starts at. | [optional] [default to 0] |

### Return type

[**\FlowHunt\Model\AmICitedSourceGroupsResponse**](../Model/AmICitedSourceGroupsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSourceUrls()`

```php
getSourceUrls($workspace_id, $domain_id, $days, $start_date, $end_date, $provider, $country, $tag_id, $segment, $url_query, $page_type, $content_format, $content_angle, $limit, $offset): \FlowHunt\Model\AmICitedSourceUrlsResponse
```

Get Source Urls

One page of the Sources page's cited-URL table, most cited first.  Takes the Sources filters, plus the three page labels, which narrow in the read so ``total`` counts every URL the table can reach. A page with no stored label on a narrowed axis is left out.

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain to summarise
$days = 30; // int | Window size ending today (UTC).
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of a custom range (UTC). With end_date, overrides days.
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of a custom range, inclusive (UTC).
$provider = 'provider_example'; // string | Any of 1–32 comma-separated provider slugs.
$country = 'country_example'; // string | Restrict the rows to a single tracking country.
$tag_id = 'tag_id_example'; // string | Any of 1–100 comma-separated tag UUIDs.
$segment = new \FlowHunt\Model\\FlowHunt\Model\CitationSegment(); // \FlowHunt\Model\CitationSegment | Narrow to one slice of the cited sources.
$url_query = 'url_query_example'; // string | Keep only cited URLs containing this text (case-insensitive).
$page_type = 'page_type_example'; // string | Keep only pages with this page type.
$content_format = 'content_format_example'; // string | Keep only pages with this content format.
$content_angle = 'content_angle_example'; // string | Keep only pages with this content angle.
$limit = 50; // int | How many URL rows to return.
$offset = 0; // int | Row offset the page starts at.

try {
    $result = $apiInstance->getSourceUrls($workspace_id, $domain_id, $days, $start_date, $end_date, $provider, $country, $tag_id, $segment, $url_query, $page_type, $content_format, $content_angle, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getSourceUrls: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain to summarise | |
| **days** | **int**| Window size ending today (UTC). | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day of a custom range (UTC). With end_date, overrides days. | [optional] |
| **end_date** | **\DateTime**| Last day of a custom range, inclusive (UTC). | [optional] |
| **provider** | **string**| Any of 1–32 comma-separated provider slugs. | [optional] |
| **country** | **string**| Restrict the rows to a single tracking country. | [optional] |
| **tag_id** | **string**| Any of 1–100 comma-separated tag UUIDs. | [optional] |
| **segment** | [**\FlowHunt\Model\CitationSegment**](../Model/.md)| Narrow to one slice of the cited sources. | [optional] |
| **url_query** | **string**| Keep only cited URLs containing this text (case-insensitive). | [optional] |
| **page_type** | **string**| Keep only pages with this page type. | [optional] |
| **content_format** | **string**| Keep only pages with this content format. | [optional] |
| **content_angle** | **string**| Keep only pages with this content angle. | [optional] |
| **limit** | **int**| How many URL rows to return. | [optional] [default to 50] |
| **offset** | **int**| Row offset the page starts at. | [optional] [default to 0] |

### Return type

[**\FlowHunt\Model\AmICitedSourceUrlsResponse**](../Model/AmICitedSourceUrlsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSourcesMetrics()`

```php
getSourcesMetrics($workspace_id, $domain_id, $days, $start_date, $end_date, $provider, $country, $tag_id, $segment, $url_query): \FlowHunt\Model\AmICitedSourcesMetricsResponse
```

Get Sources Metrics

Full metric payload for the Sources page — header counters, citations over time (by provider and by top domain), the source × provider citation matrix (domain + URL), and the ranked domain / URL tables. All computed from real ``amicited_sources`` data.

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain to summarise
$days = 30; // int | Window size ending today (UTC).
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of a custom range (UTC). With end_date, overrides days.
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of a custom range, inclusive (UTC).
$provider = 'provider_example'; // string | Any of 1–32 comma-separated provider slugs.
$country = 'country_example'; // string | Restrict results to a single tracking country (ISO alpha-2, e.g. 'US', 'DE'). Omit for all countries.
$tag_id = 'tag_id_example'; // string | Any of 1–100 comma-separated tag UUIDs.
$segment = new \FlowHunt\Model\\FlowHunt\Model\CitationSegment(); // \FlowHunt\Model\CitationSegment | Narrow every figure to one slice of the cited sources: 'offsite' (every host but the tracked domain), a platform ('youtube', 'linkedin', 'reddit', 'facebook', 'medium', 'wikipedia', 'x'), or a source type ('ugc' for every platform, 'edu', 'org', 'other'). Omit for all sources.
$url_query = 'url_query_example'; // string | Narrow every figure to cited URLs containing this text (case-insensitive).

try {
    $result = $apiInstance->getSourcesMetrics($workspace_id, $domain_id, $days, $start_date, $end_date, $provider, $country, $tag_id, $segment, $url_query);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->getSourcesMetrics: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain to summarise | |
| **days** | **int**| Window size ending today (UTC). | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day of a custom range (UTC). With end_date, overrides days. | [optional] |
| **end_date** | **\DateTime**| Last day of a custom range, inclusive (UTC). | [optional] |
| **provider** | **string**| Any of 1–32 comma-separated provider slugs. | [optional] |
| **country** | **string**| Restrict results to a single tracking country (ISO alpha-2, e.g. &#39;US&#39;, &#39;DE&#39;). Omit for all countries. | [optional] |
| **tag_id** | **string**| Any of 1–100 comma-separated tag UUIDs. | [optional] |
| **segment** | [**\FlowHunt\Model\CitationSegment**](../Model/.md)| Narrow every figure to one slice of the cited sources: &#39;offsite&#39; (every host but the tracked domain), a platform (&#39;youtube&#39;, &#39;linkedin&#39;, &#39;reddit&#39;, &#39;facebook&#39;, &#39;medium&#39;, &#39;wikipedia&#39;, &#39;x&#39;), or a source type (&#39;ugc&#39; for every platform, &#39;edu&#39;, &#39;org&#39;, &#39;other&#39;). Omit for all sources. | [optional] |
| **url_query** | **string**| Narrow every figure to cited URLs containing this text (case-insensitive). | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedSourcesMetricsResponse**](../Model/AmICitedSourcesMetricsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listPromptCitationReports()`

```php
listPromptCitationReports($workspace_id, $domain_id, $prompt_id): \FlowHunt\Model\CitationReportListResponse
```

List Prompt Citation Reports

List previously generated Compare-any-URL reports for a prompt (#6431).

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain
$prompt_id = 'prompt_id_example'; // string | Prompt the reports belong to

try {
    $result = $apiInstance->listPromptCitationReports($workspace_id, $domain_id, $prompt_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->listPromptCitationReports: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain | |
| **prompt_id** | **string**| Prompt the reports belong to | |

### Return type

[**\FlowHunt\Model\CitationReportListResponse**](../Model/CitationReportListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `regenerateDomainSemanticMap()`

```php
regenerateDomainSemanticMap($workspace_id, $domain_id): \FlowHunt\Model\SemanticMapRegenerateResponse
```

Regenerate Domain Semantic Map

Force a domain-wide semantic-map rebuild (bypasses the daily throttle).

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain to map

try {
    $result = $apiInstance->regenerateDomainSemanticMap($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->regenerateDomainSemanticMap: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain to map | |

### Return type

[**\FlowHunt\Model\SemanticMapRegenerateResponse**](../Model/SemanticMapRegenerateResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `regeneratePromptSemanticMap()`

```php
regeneratePromptSemanticMap($semantic_map_regenerate_request): \FlowHunt\Model\SemanticMapRegenerateResponse
```

Regenerate Prompt Semantic Map

Enqueue semantic scatter-map regeneration for one prompt.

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


$apiInstance = new FlowHunt\Api\AmICitedAnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$semantic_map_regenerate_request = new \FlowHunt\Model\SemanticMapRegenerateRequest(); // \FlowHunt\Model\SemanticMapRegenerateRequest

try {
    $result = $apiInstance->regeneratePromptSemanticMap($semantic_map_regenerate_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnalyticsApi->regeneratePromptSemanticMap: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **semantic_map_regenerate_request** | [**\FlowHunt\Model\SemanticMapRegenerateRequest**](../Model/SemanticMapRegenerateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\SemanticMapRegenerateResponse**](../Model/SemanticMapRegenerateResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
