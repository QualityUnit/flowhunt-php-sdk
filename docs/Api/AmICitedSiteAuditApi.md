# FlowHunt\AmICitedSiteAuditApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**confirmSiteAudit()**](AmICitedSiteAuditApi.md#confirmSiteAudit) | **POST** /v2/amicited/domains/{domain_id}/site-audit/runs | Confirm Site Audit |
| [**createLighthouseReport()**](AmICitedSiteAuditApi.md#createLighthouseReport) | **POST** /v2/amicited/domains/{domain_id}/site-audit/lighthouse-reports | Create Lighthouse Report |
| [**createSiteAuditSitemapDiscovery()**](AmICitedSiteAuditApi.md#createSiteAuditSitemapDiscovery) | **POST** /v2/amicited/domains/{domain_id}/site-audit/sitemap-discoveries | Create Site Audit Sitemap Discovery |
| [**exportSiteAuditRuleLinks()**](AmICitedSiteAuditApi.md#exportSiteAuditRuleLinks) | **GET** /v2/amicited/domains/{domain_id}/site-audit/rule-links/export | Export Site Audit Rule Links |
| [**exportSiteAuditSignalPages()**](AmICitedSiteAuditApi.md#exportSiteAuditSignalPages) | **GET** /v2/amicited/domains/{domain_id}/site-audit/signal-pages/export | Export Site Audit Signal Pages |
| [**getLighthouseReport()**](AmICitedSiteAuditApi.md#getLighthouseReport) | **GET** /v2/amicited/domains/{domain_id}/site-audit/lighthouse-reports/{report_id} | Get Lighthouse Report |
| [**getSiteAuditAnchorAlignment()**](AmICitedSiteAuditApi.md#getSiteAuditAnchorAlignment) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-alignment | Get Site Audit Anchor Alignment |
| [**getSiteAuditAnchorTexts()**](AmICitedSiteAuditApi.md#getSiteAuditAnchorTexts) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-texts | Get Site Audit Anchor Texts |
| [**getSiteAuditInternalLinks()**](AmICitedSiteAuditApi.md#getSiteAuditInternalLinks) | **GET** /v2/amicited/domains/{domain_id}/site-audit/internal-links | Get Site Audit Internal Links |
| [**getSiteAuditLiveResults()**](AmICitedSiteAuditApi.md#getSiteAuditLiveResults) | **GET** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id}/live | Get Site Audit Live Results |
| [**getSiteAuditOverview()**](AmICitedSiteAuditApi.md#getSiteAuditOverview) | **GET** /v2/amicited/domains/{domain_id}/site-audit/overview | Get Site Audit Overview |
| [**getSiteAuditResponseTimes()**](AmICitedSiteAuditApi.md#getSiteAuditResponseTimes) | **GET** /v2/amicited/domains/{domain_id}/site-audit/response-times | Get Site Audit Response Times |
| [**getSiteAuditRuleLinkDrift()**](AmICitedSiteAuditApi.md#getSiteAuditRuleLinkDrift) | **GET** /v2/amicited/domains/{domain_id}/site-audit/rule-link-drift | Get Site Audit Rule Link Drift |
| [**getSiteAuditRun()**](AmICitedSiteAuditApi.md#getSiteAuditRun) | **GET** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id} | Get Site Audit Run |
| [**getSiteAuditSignalCorrelations()**](AmICitedSiteAuditApi.md#getSiteAuditSignalCorrelations) | **GET** /v2/amicited/domains/{domain_id}/site-audit/signal-correlations | Get Site Audit Signal Correlations |
| [**getSiteAuditSignalPages()**](AmICitedSiteAuditApi.md#getSiteAuditSignalPages) | **GET** /v2/amicited/domains/{domain_id}/site-audit/signal-pages | Get Site Audit Signal Pages |
| [**getSiteAuditSitemapDiscovery()**](AmICitedSiteAuditApi.md#getSiteAuditSitemapDiscovery) | **GET** /v2/amicited/domains/{domain_id}/site-audit/sitemap-discoveries/{discovery_id} | Get Site Audit Sitemap Discovery |
| [**getSiteAuditVocabulary()**](AmICitedSiteAuditApi.md#getSiteAuditVocabulary) | **GET** /v2/amicited/domains/{domain_id}/site-audit/vocabulary | Get Site Audit Vocabulary |
| [**listLighthouseReports()**](AmICitedSiteAuditApi.md#listLighthouseReports) | **GET** /v2/amicited/domains/{domain_id}/site-audit/lighthouse-reports | List Lighthouse Reports |
| [**listSiteAuditIssues()**](AmICitedSiteAuditApi.md#listSiteAuditIssues) | **GET** /v2/amicited/domains/{domain_id}/site-audit/issues | List Site Audit Issues |
| [**listSiteAuditOutboundDomains()**](AmICitedSiteAuditApi.md#listSiteAuditOutboundDomains) | **GET** /v2/amicited/domains/{domain_id}/site-audit/outbound-domains | List Site Audit Outbound Domains |
| [**listSiteAuditPageLinks()**](AmICitedSiteAuditApi.md#listSiteAuditPageLinks) | **GET** /v2/amicited/domains/{domain_id}/site-audit/links | List Site Audit Page Links |
| [**listSiteAuditPages()**](AmICitedSiteAuditApi.md#listSiteAuditPages) | **GET** /v2/amicited/domains/{domain_id}/site-audit/pages | List Site Audit Pages |
| [**listSiteAuditRuleLinks()**](AmICitedSiteAuditApi.md#listSiteAuditRuleLinks) | **GET** /v2/amicited/domains/{domain_id}/site-audit/rule-links | List Site Audit Rule Links |
| [**listSiteAuditRuns()**](AmICitedSiteAuditApi.md#listSiteAuditRuns) | **GET** /v2/amicited/domains/{domain_id}/site-audit/runs | List Site Audit Runs |
| [**quoteSiteAudit()**](AmICitedSiteAuditApi.md#quoteSiteAudit) | **POST** /v2/amicited/domains/{domain_id}/site-audit/quotes | Quote Site Audit |
| [**readSiteAuditSitemapDiscovery()**](AmICitedSiteAuditApi.md#readSiteAuditSitemapDiscovery) | **POST** /v2/amicited/domains/{domain_id}/site-audit/sitemap-discoveries/{discovery_id}/read | Read Site Audit Sitemap Discovery |
| [**runSiteAuditNow()**](AmICitedSiteAuditApi.md#runSiteAuditNow) | **POST** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id}/run-now | Run Site Audit Now |
| [**stopSiteAudit()**](AmICitedSiteAuditApi.md#stopSiteAudit) | **POST** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id}/stop | Stop Site Audit |


## `confirmSiteAudit()`

```php
confirmSiteAudit($domain_id, $workspace_id, $site_audit_confirm_request): \FlowHunt\Model\SiteAuditRunSchema
```

Confirm Site Audit

Confirm a priced scan and place it in the schedule.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$site_audit_confirm_request = new \FlowHunt\Model\SiteAuditConfirmRequest(); // \FlowHunt\Model\SiteAuditConfirmRequest

try {
    $result = $apiInstance->confirmSiteAudit($domain_id, $workspace_id, $site_audit_confirm_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->confirmSiteAudit: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **site_audit_confirm_request** | [**\FlowHunt\Model\SiteAuditConfirmRequest**](../Model/SiteAuditConfirmRequest.md)|  | |

### Return type

[**\FlowHunt\Model\SiteAuditRunSchema**](../Model/SiteAuditRunSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createLighthouseReport()`

```php
createLighthouseReport($domain_id, $workspace_id, $lighthouse_report_request): \FlowHunt\Model\LighthouseReportResponse
```

Create Lighthouse Report

Enqueue a paid Lighthouse report for one URL or audit sample.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$lighthouse_report_request = new \FlowHunt\Model\LighthouseReportRequest(); // \FlowHunt\Model\LighthouseReportRequest

try {
    $result = $apiInstance->createLighthouseReport($domain_id, $workspace_id, $lighthouse_report_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->createLighthouseReport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **lighthouse_report_request** | [**\FlowHunt\Model\LighthouseReportRequest**](../Model/LighthouseReportRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LighthouseReportResponse**](../Model/LighthouseReportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createSiteAuditSitemapDiscovery()`

```php
createSiteAuditSitemapDiscovery($domain_id, $workspace_id, $request_body): \FlowHunt\Model\SiteAuditSitemapDiscoveryResponse
```

Create Site Audit Sitemap Discovery

Queue bounded sitemap discovery before selecting files to read.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$request_body = NULL; // array<string,mixed>

try {
    $result = $apiInstance->createSiteAuditSitemapDiscovery($domain_id, $workspace_id, $request_body);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->createSiteAuditSitemapDiscovery: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **request_body** | [**array<string,mixed>**](../Model/mixed.md)|  | |

### Return type

[**\FlowHunt\Model\SiteAuditSitemapDiscoveryResponse**](../Model/SiteAuditSitemapDiscoveryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `exportSiteAuditRuleLinks()`

```php
exportSiteAuditRuleLinks($domain_id, $workspace_id, $filter, $run_id, $rule_id, $authored_only, $sort, $descending, $limit, $offset): \FlowHunt\Model\SiteAuditRuleLinksResponse
```

Export Site Audit Rule Links

Return every edge the filter matches, unpaged, for the table's CSV export.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$filter = array('filter_example'); // string[]
$run_id = 'run_id_example'; // string
$rule_id = 'rule_id_example'; // string
$authored_only = true; // bool
$sort = 'links'; // string
$descending = true; // bool
$limit = 50; // int
$offset = 0; // int

try {
    $result = $apiInstance->exportSiteAuditRuleLinks($domain_id, $workspace_id, $filter, $run_id, $rule_id, $authored_only, $sort, $descending, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->exportSiteAuditRuleLinks: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **run_id** | **string**|  | [optional] |
| **rule_id** | **string**|  | [optional] |
| **authored_only** | **bool**|  | [optional] [default to true] |
| **sort** | **string**|  | [optional] [default to &#39;links&#39;] |
| **descending** | **bool**|  | [optional] [default to true] |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\FlowHunt\Model\SiteAuditRuleLinksResponse**](../Model/SiteAuditRuleLinksResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `exportSiteAuditSignalPages()`

```php
exportSiteAuditSignalPages($domain_id, $signal, $workspace_id, $run_id, $sort, $descending): \FlowHunt\Model\SiteAuditSignalPagesResponse
```

Export Site Audit Signal Pages

Return a capped, unpaged URL list for signal CSV export.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$signal = 'signal_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$run_id = 'run_id_example'; // string
$sort = 'signal_value'; // string
$descending = false; // bool

try {
    $result = $apiInstance->exportSiteAuditSignalPages($domain_id, $signal, $workspace_id, $run_id, $sort, $descending);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->exportSiteAuditSignalPages: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **signal** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **run_id** | **string**|  | [optional] |
| **sort** | **string**|  | [optional] [default to &#39;signal_value&#39;] |
| **descending** | **bool**|  | [optional] [default to false] |

### Return type

[**\FlowHunt\Model\SiteAuditSignalPagesResponse**](../Model/SiteAuditSignalPagesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getLighthouseReport()`

```php
getLighthouseReport($domain_id, $report_id, $workspace_id, $page_url): \FlowHunt\Model\LighthouseReportResponse
```

Get Lighthouse Report

Read one tenant-scoped Lighthouse report or exact page result.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$report_id = 'report_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$page_url = 'page_url_example'; // string

try {
    $result = $apiInstance->getLighthouseReport($domain_id, $report_id, $workspace_id, $page_url);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->getLighthouseReport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **report_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **page_url** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\LighthouseReportResponse**](../Model/LighthouseReportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteAuditAnchorAlignment()`

```php
getSiteAuditAnchorAlignment($domain_id, $workspace_id, $url): \FlowHunt\Model\SiteAuditAnchorAlignmentResponse
```

Get Site Audit Anchor Alignment

Compare internal anchors with organic queries and paid search terms.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$url = 'url_example'; // string

try {
    $result = $apiInstance->getSiteAuditAnchorAlignment($domain_id, $workspace_id, $url);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->getSiteAuditAnchorAlignment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **url** | **string**|  | |

### Return type

[**\FlowHunt\Model\SiteAuditAnchorAlignmentResponse**](../Model/SiteAuditAnchorAlignmentResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteAuditAnchorTexts()`

```php
getSiteAuditAnchorTexts($domain_id, $workspace_id, $run_id, $link_type): \FlowHunt\Model\SiteAuditAnchorTextsResponse
```

Get Site Audit Anchor Texts

Return what a domain's internal anchors say and what they break.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$run_id = 'run_id_example'; // string
$link_type = 'all'; // string | Which links to count: all, editorial, furniture, or one placement

try {
    $result = $apiInstance->getSiteAuditAnchorTexts($domain_id, $workspace_id, $run_id, $link_type);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->getSiteAuditAnchorTexts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **run_id** | **string**|  | [optional] |
| **link_type** | **string**| Which links to count: all, editorial, furniture, or one placement | [optional] [default to &#39;all&#39;] |

### Return type

[**\FlowHunt\Model\SiteAuditAnchorTextsResponse**](../Model/SiteAuditAnchorTextsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteAuditInternalLinks()`

```php
getSiteAuditInternalLinks($domain_id, $workspace_id, $start_date, $end_date, $run_id): \FlowHunt\Model\SiteAuditInternalLinksResponse
```

Get Site Audit Internal Links

Return how a finished scan's internal links are spread and what they earn.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Start of the traffic window (UTC); omit both start_date and end_date for a trailing 28-day window ending yesterday
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | End of the traffic window (UTC, inclusive)
$run_id = 'run_id_example'; // string

try {
    $result = $apiInstance->getSiteAuditInternalLinks($domain_id, $workspace_id, $start_date, $end_date, $run_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->getSiteAuditInternalLinks: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **start_date** | **\DateTime**| Start of the traffic window (UTC); omit both start_date and end_date for a trailing 28-day window ending yesterday | [optional] |
| **end_date** | **\DateTime**| End of the traffic window (UTC, inclusive) | [optional] |
| **run_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\SiteAuditInternalLinksResponse**](../Model/SiteAuditInternalLinksResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteAuditLiveResults()`

```php
getSiteAuditLiveResults($domain_id, $run_id, $workspace_id, $limit, $offset, $sort, $descending, $search): \FlowHunt\Model\SiteAuditLiveResponse
```

Get Site Audit Live Results

Return durable extraction facts while one audit run is live.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$run_id = 'run_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$limit = 50; // int
$offset = 0; // int
$sort = 'sort_example'; // string
$descending = True; // bool
$search = 'search_example'; // string

try {
    $result = $apiInstance->getSiteAuditLiveResults($domain_id, $run_id, $workspace_id, $limit, $offset, $sort, $descending, $search);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->getSiteAuditLiveResults: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **run_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |
| **sort** | **string**|  | [optional] |
| **descending** | **bool**|  | [optional] |
| **search** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\SiteAuditLiveResponse**](../Model/SiteAuditLiveResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteAuditOverview()`

```php
getSiteAuditOverview($domain_id, $workspace_id, $run_id): \FlowHunt\Model\SiteAuditOverviewResponse
```

Get Site Audit Overview

Return technical, issue, and graph headlines for a finished scan.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$run_id = 'run_id_example'; // string

try {
    $result = $apiInstance->getSiteAuditOverview($domain_id, $workspace_id, $run_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->getSiteAuditOverview: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **run_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\SiteAuditOverviewResponse**](../Model/SiteAuditOverviewResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteAuditResponseTimes()`

```php
getSiteAuditResponseTimes($domain_id, $workspace_id, $run_id): \FlowHunt\Model\SiteAuditResponseTimesResponse
```

Get Site Audit Response Times

Return response-time percentiles and failures for a finished scan.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$run_id = 'run_id_example'; // string

try {
    $result = $apiInstance->getSiteAuditResponseTimes($domain_id, $workspace_id, $run_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->getSiteAuditResponseTimes: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **run_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\SiteAuditResponseTimesResponse**](../Model/SiteAuditResponseTimesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteAuditRuleLinkDrift()`

```php
getSiteAuditRuleLinkDrift($domain_id, $workspace_id, $filter, $run_id, $rule_id, $authored_only): \FlowHunt\Model\SiteAuditRuleLinkDriftResponse
```

Get Site Audit Rule Link Drift

Return drift averages, bands and the traffic heat map behind the charts.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$filter = array('filter_example'); // string[]
$run_id = 'run_id_example'; // string
$rule_id = 'rule_id_example'; // string
$authored_only = true; // bool

try {
    $result = $apiInstance->getSiteAuditRuleLinkDrift($domain_id, $workspace_id, $filter, $run_id, $rule_id, $authored_only);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->getSiteAuditRuleLinkDrift: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **run_id** | **string**|  | [optional] |
| **rule_id** | **string**|  | [optional] |
| **authored_only** | **bool**|  | [optional] [default to true] |

### Return type

[**\FlowHunt\Model\SiteAuditRuleLinkDriftResponse**](../Model/SiteAuditRuleLinkDriftResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteAuditRun()`

```php
getSiteAuditRun($domain_id, $run_id, $workspace_id): \FlowHunt\Model\SiteAuditRunSchema
```

Get Site Audit Run

Return one scan and its current progress.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$run_id = 'run_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getSiteAuditRun($domain_id, $run_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->getSiteAuditRun: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **run_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\SiteAuditRunSchema**](../Model/SiteAuditRunSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteAuditSignalCorrelations()`

```php
getSiteAuditSignalCorrelations($domain_id, $workspace_id, $run_id): \FlowHunt\Model\SiteAuditSignalCorrelationsResponse
```

Get Site Audit Signal Correlations

Compare audit page signals with recent organic search positions.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$run_id = 'run_id_example'; // string

try {
    $result = $apiInstance->getSiteAuditSignalCorrelations($domain_id, $workspace_id, $run_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->getSiteAuditSignalCorrelations: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **run_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\SiteAuditSignalCorrelationsResponse**](../Model/SiteAuditSignalCorrelationsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteAuditSignalPages()`

```php
getSiteAuditSignalPages($domain_id, $signal, $workspace_id, $run_id, $limit, $offset, $sort, $descending): \FlowHunt\Model\SiteAuditSignalPagesResponse
```

Get Site Audit Signal Pages

List audited URLs and their value for one signal.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$signal = 'signal_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$run_id = 'run_id_example'; // string
$limit = 50; // int
$offset = 0; // int
$sort = 'signal_value'; // string
$descending = false; // bool

try {
    $result = $apiInstance->getSiteAuditSignalPages($domain_id, $signal, $workspace_id, $run_id, $limit, $offset, $sort, $descending);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->getSiteAuditSignalPages: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **signal** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **run_id** | **string**|  | [optional] |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |
| **sort** | **string**|  | [optional] [default to &#39;signal_value&#39;] |
| **descending** | **bool**|  | [optional] [default to false] |

### Return type

[**\FlowHunt\Model\SiteAuditSignalPagesResponse**](../Model/SiteAuditSignalPagesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteAuditSitemapDiscovery()`

```php
getSiteAuditSitemapDiscovery($domain_id, $discovery_id, $workspace_id): \FlowHunt\Model\SiteAuditSitemapDiscoveryResponse
```

Get Site Audit Sitemap Discovery

Poll inventory, selected-file progress, expiry and recoverable errors.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$discovery_id = 'discovery_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getSiteAuditSitemapDiscovery($domain_id, $discovery_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->getSiteAuditSitemapDiscovery: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **discovery_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\SiteAuditSitemapDiscoveryResponse**](../Model/SiteAuditSitemapDiscoveryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSiteAuditVocabulary()`

```php
getSiteAuditVocabulary($domain_id, $workspace_id, $run_id, $link_type, $source): \FlowHunt\Model\SiteAuditVocabularyResponse
```

Get Site Audit Vocabulary

Return the words a domain links with beside the words it is found by.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$run_id = 'run_id_example'; // string
$link_type = 'all'; // string | Which links to count: all, editorial, furniture, or one placement
$source = 'organic'; // string | Which vocabulary to compare against: organic search terms, the paid keywords bid on, or the paid search terms people typed

try {
    $result = $apiInstance->getSiteAuditVocabulary($domain_id, $workspace_id, $run_id, $link_type, $source);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->getSiteAuditVocabulary: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **run_id** | **string**|  | [optional] |
| **link_type** | **string**| Which links to count: all, editorial, furniture, or one placement | [optional] [default to &#39;all&#39;] |
| **source** | **string**| Which vocabulary to compare against: organic search terms, the paid keywords bid on, or the paid search terms people typed | [optional] [default to &#39;organic&#39;] |

### Return type

[**\FlowHunt\Model\SiteAuditVocabularyResponse**](../Model/SiteAuditVocabularyResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listLighthouseReports()`

```php
listLighthouseReports($domain_id, $workspace_id, $cursor, $limit): \FlowHunt\Model\LighthouseReportHistoryResponse
```

List Lighthouse Reports

List durable Lighthouse executions newest first.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$cursor = 'cursor_example'; // string
$limit = 20; // int

try {
    $result = $apiInstance->listLighthouseReports($domain_id, $workspace_id, $cursor, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->listLighthouseReports: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **cursor** | **string**|  | [optional] |
| **limit** | **int**|  | [optional] [default to 20] |

### Return type

[**\FlowHunt\Model\LighthouseReportHistoryResponse**](../Model/LighthouseReportHistoryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSiteAuditIssues()`

```php
listSiteAuditIssues($domain_id, $workspace_id, $code, $run_id, $limit, $offset, $sort, $descending, $search): \FlowHunt\Model\SiteAuditIssuesResponse
```

List Site Audit Issues

List pages that trip one issue code.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$code = 'code_example'; // string | Issue code from the site-audit overview
$run_id = 'run_id_example'; // string
$limit = 50; // int
$offset = 0; // int
$sort = 'sort_example'; // string
$descending = True; // bool
$search = 'search_example'; // string

try {
    $result = $apiInstance->listSiteAuditIssues($domain_id, $workspace_id, $code, $run_id, $limit, $offset, $sort, $descending, $search);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->listSiteAuditIssues: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **code** | **string**| Issue code from the site-audit overview | |
| **run_id** | **string**|  | [optional] |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |
| **sort** | **string**|  | [optional] |
| **descending** | **bool**|  | [optional] |
| **search** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\SiteAuditIssuesResponse**](../Model/SiteAuditIssuesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSiteAuditOutboundDomains()`

```php
listSiteAuditOutboundDomains($domain_id, $workspace_id, $limit, $offset, $sort, $descending, $search): \FlowHunt\Model\SiteAuditOutboundDomainsResponse
```

List Site Audit Outbound Domains

List the foreign domains receiving the domain's outbound links.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$limit = 50; // int
$offset = 0; // int
$sort = 'sort_example'; // string
$descending = True; // bool
$search = 'search_example'; // string

try {
    $result = $apiInstance->listSiteAuditOutboundDomains($domain_id, $workspace_id, $limit, $offset, $sort, $descending, $search);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->listSiteAuditOutboundDomains: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |
| **sort** | **string**|  | [optional] |
| **descending** | **bool**|  | [optional] |
| **search** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\SiteAuditOutboundDomainsResponse**](../Model/SiteAuditOutboundDomainsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSiteAuditPageLinks()`

```php
listSiteAuditPageLinks($domain_id, $workspace_id, $url, $direction, $include_removed, $limit, $offset): \FlowHunt\Model\SiteAuditLinksResponse
```

List Site Audit Page Links

List current or historical inbound or outbound page links.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$url = 'url_example'; // string
$direction = 'inbound'; // string
$include_removed = false; // bool
$limit = 50; // int
$offset = 0; // int

try {
    $result = $apiInstance->listSiteAuditPageLinks($domain_id, $workspace_id, $url, $direction, $include_removed, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->listSiteAuditPageLinks: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **url** | **string**|  | |
| **direction** | **string**|  | [optional] [default to &#39;inbound&#39;] |
| **include_removed** | **bool**|  | [optional] [default to false] |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\FlowHunt\Model\SiteAuditLinksResponse**](../Model/SiteAuditLinksResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSiteAuditPages()`

```php
listSiteAuditPages($domain_id, $workspace_id, $run_id, $sort, $descending, $search, $page_type, $content_format, $content_angle, $filter, $limit, $offset): \FlowHunt\Model\SiteAuditPagesResponse
```

List Site Audit Pages

List one scan's pages alongside internal-link and traffic metrics.  `filter` stacks conditions on the page itself: `inbound_internal:lte:0` for orphans, `in_sitemap:is:yes`, `click_depth:gte:4`, `organic_clicks:lte:0`, `page:contains:/blog/`, and the paid and impression equivalents. The same list the link-rule import wizard's page step sends, so what a reader sees while choosing pages is what the import narrows by.  `page_type`, `content_format` and `content_angle` narrow on the three page labels instead, each independently. A page with no stored label on a narrowed axis is left out rather than kept, because the filter asks for pages that *are* that kind.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$run_id = 'run_id_example'; // string
$sort = 'pagerank'; // string
$descending = true; // bool
$search = 'search_example'; // string
$page_type = 'page_type_example'; // string
$content_format = 'content_format_example'; // string
$content_angle = 'content_angle_example'; // string
$filter = array('filter_example'); // string[]
$limit = 50; // int
$offset = 0; // int

try {
    $result = $apiInstance->listSiteAuditPages($domain_id, $workspace_id, $run_id, $sort, $descending, $search, $page_type, $content_format, $content_angle, $filter, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->listSiteAuditPages: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **run_id** | **string**|  | [optional] |
| **sort** | **string**|  | [optional] [default to &#39;pagerank&#39;] |
| **descending** | **bool**|  | [optional] [default to true] |
| **search** | **string**|  | [optional] |
| **page_type** | **string**|  | [optional] |
| **content_format** | **string**|  | [optional] |
| **content_angle** | **string**|  | [optional] |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\FlowHunt\Model\SiteAuditPagesResponse**](../Model/SiteAuditPagesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSiteAuditRuleLinks()`

```php
listSiteAuditRuleLinks($domain_id, $workspace_id, $filter, $run_id, $rule_id, $authored_only, $sort, $descending, $limit, $offset): \FlowHunt\Model\SiteAuditRuleLinksResponse
```

List Site Audit Rule Links

List internal edges, decorated with the link-building rule behind each.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$filter = array('filter_example'); // string[]
$run_id = 'run_id_example'; // string
$rule_id = 'rule_id_example'; // string
$authored_only = true; // bool
$sort = 'links'; // string
$descending = true; // bool
$limit = 50; // int
$offset = 0; // int

try {
    $result = $apiInstance->listSiteAuditRuleLinks($domain_id, $workspace_id, $filter, $run_id, $rule_id, $authored_only, $sort, $descending, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->listSiteAuditRuleLinks: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **run_id** | **string**|  | [optional] |
| **rule_id** | **string**|  | [optional] |
| **authored_only** | **bool**|  | [optional] [default to true] |
| **sort** | **string**|  | [optional] [default to &#39;links&#39;] |
| **descending** | **bool**|  | [optional] [default to true] |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\FlowHunt\Model\SiteAuditRuleLinksResponse**](../Model/SiteAuditRuleLinksResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSiteAuditRuns()`

```php
listSiteAuditRuns($domain_id, $workspace_id, $limit, $offset): \FlowHunt\Model\SiteAuditRunsResponse
```

List Site Audit Runs

List the domain's scheduled, active, and completed scans.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$limit = 20; // int
$offset = 0; // int

try {
    $result = $apiInstance->listSiteAuditRuns($domain_id, $workspace_id, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->listSiteAuditRuns: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **limit** | **int**|  | [optional] [default to 20] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\FlowHunt\Model\SiteAuditRunsResponse**](../Model/SiteAuditRunsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `quoteSiteAudit()`

```php
quoteSiteAudit($domain_id, $workspace_id, $site_audit_quote_request): \FlowHunt\Model\SiteAuditQuoteResponse
```

Quote Site Audit

Price a scan before it is confirmed or scheduled.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$site_audit_quote_request = new \FlowHunt\Model\SiteAuditQuoteRequest(); // \FlowHunt\Model\SiteAuditQuoteRequest

try {
    $result = $apiInstance->quoteSiteAudit($domain_id, $workspace_id, $site_audit_quote_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->quoteSiteAudit: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **site_audit_quote_request** | [**\FlowHunt\Model\SiteAuditQuoteRequest**](../Model/SiteAuditQuoteRequest.md)|  | |

### Return type

[**\FlowHunt\Model\SiteAuditQuoteResponse**](../Model/SiteAuditQuoteResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `readSiteAuditSitemapDiscovery()`

```php
readSiteAuditSitemapDiscovery($domain_id, $discovery_id, $workspace_id, $site_audit_sitemap_read_request): \FlowHunt\Model\SiteAuditSitemapDiscoveryResponse
```

Read Site Audit Sitemap Discovery

Read selected discovered files, optionally retrying failed files.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$discovery_id = 'discovery_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$site_audit_sitemap_read_request = new \FlowHunt\Model\SiteAuditSitemapReadRequest(); // \FlowHunt\Model\SiteAuditSitemapReadRequest

try {
    $result = $apiInstance->readSiteAuditSitemapDiscovery($domain_id, $discovery_id, $workspace_id, $site_audit_sitemap_read_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->readSiteAuditSitemapDiscovery: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **discovery_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **site_audit_sitemap_read_request** | [**\FlowHunt\Model\SiteAuditSitemapReadRequest**](../Model/SiteAuditSitemapReadRequest.md)|  | |

### Return type

[**\FlowHunt\Model\SiteAuditSitemapDiscoveryResponse**](../Model/SiteAuditSitemapDiscoveryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `runSiteAuditNow()`

```php
runSiteAuditNow($domain_id, $run_id, $workspace_id): \FlowHunt\Model\SiteAuditRunSchema
```

Run Site Audit Now

Start a scheduled periodic scan once now; the schedule stays as it is.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$run_id = 'run_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->runSiteAuditNow($domain_id, $run_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->runSiteAuditNow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **run_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\SiteAuditRunSchema**](../Model/SiteAuditRunSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `stopSiteAudit()`

```php
stopSiteAudit($domain_id, $run_id, $workspace_id): \FlowHunt\Model\SiteAuditStopResponse
```

Stop Site Audit

Request a graceful stop for one active scan.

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


$apiInstance = new FlowHunt\Api\AmICitedSiteAuditApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$run_id = 'run_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->stopSiteAudit($domain_id, $run_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSiteAuditApi->stopSiteAudit: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **run_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\SiteAuditStopResponse**](../Model/SiteAuditStopResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
