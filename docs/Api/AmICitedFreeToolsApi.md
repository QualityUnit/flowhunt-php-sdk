# FlowHunt\AmICitedFreeToolsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAmicitedBrandVisibilityRun()**](AmICitedFreeToolsApi.md#getAmicitedBrandVisibilityRun) | **GET** /v2/amicited/free-tools/brand-visibility/runs/{run_id} | Get Amicited Brand Visibility Run |
| [**getAmicitedLlmsTxtRun()**](AmICitedFreeToolsApi.md#getAmicitedLlmsTxtRun) | **GET** /v2/amicited/free-tools/llms-txt/runs/{run_id} | Get Amicited Llms Txt Run |
| [**getAmicitedQueryFanoutRun()**](AmICitedFreeToolsApi.md#getAmicitedQueryFanoutRun) | **GET** /v2/amicited/free-tools/query-fanout/runs/{run_id} | Get Amicited Query Fanout Run |
| [**getAmicitedSiteHealthRun()**](AmICitedFreeToolsApi.md#getAmicitedSiteHealthRun) | **GET** /v2/amicited/free-tools/site-health/runs/{run_id} | Get Amicited Site Health Run |
| [**getAmicitedWatermarkDetectionRun()**](AmICitedFreeToolsApi.md#getAmicitedWatermarkDetectionRun) | **GET** /v2/amicited/free-tools/watermark-detection/runs/{run_id} | Get Amicited Watermark Detection Run |
| [**getAmicitedWatermarkRemovalRun()**](AmICitedFreeToolsApi.md#getAmicitedWatermarkRemovalRun) | **GET** /v2/amicited/free-tools/watermark-removal/runs/{run_id} | Get Amicited Watermark Removal Run |
| [**startAmicitedBrandVisibilityRun()**](AmICitedFreeToolsApi.md#startAmicitedBrandVisibilityRun) | **POST** /v2/amicited/free-tools/brand-visibility/runs | Start Amicited Brand Visibility Run |
| [**startAmicitedLlmsTxtRun()**](AmICitedFreeToolsApi.md#startAmicitedLlmsTxtRun) | **POST** /v2/amicited/free-tools/llms-txt/runs | Start Amicited Llms Txt Run |
| [**startAmicitedQueryFanoutRun()**](AmICitedFreeToolsApi.md#startAmicitedQueryFanoutRun) | **POST** /v2/amicited/free-tools/query-fanout/runs | Start Amicited Query Fanout Run |
| [**startAmicitedSiteHealthRun()**](AmICitedFreeToolsApi.md#startAmicitedSiteHealthRun) | **POST** /v2/amicited/free-tools/site-health/runs | Start Amicited Site Health Run |
| [**startAmicitedWatermarkDetectionRun()**](AmICitedFreeToolsApi.md#startAmicitedWatermarkDetectionRun) | **POST** /v2/amicited/free-tools/watermark-detection/runs | Start Amicited Watermark Detection Run |
| [**startAmicitedWatermarkRemovalRun()**](AmICitedFreeToolsApi.md#startAmicitedWatermarkRemovalRun) | **POST** /v2/amicited/free-tools/watermark-removal/runs | Start Amicited Watermark Removal Run |


## `getAmicitedBrandVisibilityRun()`

```php
getAmicitedBrandVisibilityRun($run_id, $workspace_id): \FlowHunt\Model\AmICitedBrandVisibilityRunResponse
```

Get Amicited Brand Visibility Run

Poll a Brand Visibility report.  Returns the same document throughout: ``status`` plus a per-provider ``status`` the client renders as the loading indicator, filling in scores as each model finishes. 404 once the run's Redis TTL has lapsed.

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


$apiInstance = new FlowHunt\Api\AmICitedFreeToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$run_id = 'run_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getAmicitedBrandVisibilityRun($run_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedFreeToolsApi->getAmicitedBrandVisibilityRun: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **run_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\AmICitedBrandVisibilityRunResponse**](../Model/AmICitedBrandVisibilityRunResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAmicitedLlmsTxtRun()`

```php
getAmicitedLlmsTxtRun($run_id, $workspace_id): \FlowHunt\Model\AmICitedLlmsTxtRunResponse
```

Get Amicited Llms Txt Run

Poll an llms.txt run; 404 once its Redis TTL has lapsed.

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


$apiInstance = new FlowHunt\Api\AmICitedFreeToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$run_id = 'run_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getAmicitedLlmsTxtRun($run_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedFreeToolsApi->getAmicitedLlmsTxtRun: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **run_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\AmICitedLlmsTxtRunResponse**](../Model/AmICitedLlmsTxtRunResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAmicitedQueryFanoutRun()`

```php
getAmicitedQueryFanoutRun($run_id, $workspace_id): \FlowHunt\Model\AmICitedQueryFanOutRunResponse
```

Get Amicited Query Fanout Run

Poll a Query Fan-Out run; 404 once its Redis TTL has lapsed.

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


$apiInstance = new FlowHunt\Api\AmICitedFreeToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$run_id = 'run_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getAmicitedQueryFanoutRun($run_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedFreeToolsApi->getAmicitedQueryFanoutRun: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **run_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\AmICitedQueryFanOutRunResponse**](../Model/AmICitedQueryFanOutRunResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAmicitedSiteHealthRun()`

```php
getAmicitedSiteHealthRun($run_id, $workspace_id): \FlowHunt\Model\AmICitedSiteHealthRunResponse
```

Get Amicited Site Health Run

Poll a Website Health Check; 404 once its Redis TTL has lapsed.  Returns the same document throughout: ``phase`` climbs through the probe's stages while ``report`` fills in a pillar at a time, so the client can render a progressing score before the run finishes.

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


$apiInstance = new FlowHunt\Api\AmICitedFreeToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$run_id = 'run_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getAmicitedSiteHealthRun($run_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedFreeToolsApi->getAmicitedSiteHealthRun: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **run_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\AmICitedSiteHealthRunResponse**](../Model/AmICitedSiteHealthRunResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAmicitedWatermarkDetectionRun()`

```php
getAmicitedWatermarkDetectionRun($run_id, $workspace_id): \FlowHunt\Model\AmICitedWatermarkDetectionRunResponse
```

Get Amicited Watermark Detection Run

Poll detector-scoped text watermark verification.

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


$apiInstance = new FlowHunt\Api\AmICitedFreeToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$run_id = 'run_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getAmicitedWatermarkDetectionRun($run_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedFreeToolsApi->getAmicitedWatermarkDetectionRun: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **run_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\AmICitedWatermarkDetectionRunResponse**](../Model/AmICitedWatermarkDetectionRunResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAmicitedWatermarkRemovalRun()`

```php
getAmicitedWatermarkRemovalRun($run_id, $workspace_id): \FlowHunt\Model\AmICitedWatermarkRemovalRunResponse
```

Get Amicited Watermark Removal Run

Poll a server-configured semantic transformation.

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


$apiInstance = new FlowHunt\Api\AmICitedFreeToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$run_id = 'run_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getAmicitedWatermarkRemovalRun($run_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedFreeToolsApi->getAmicitedWatermarkRemovalRun: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **run_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\AmICitedWatermarkRemovalRunResponse**](../Model/AmICitedWatermarkRemovalRunResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `startAmicitedBrandVisibilityRun()`

```php
startAmicitedBrandVisibilityRun($workspace_id, $am_i_cited_brand_visibility_run_request): \FlowHunt\Model\AmICitedBrandVisibilityRunResponse
```

Start Amicited Brand Visibility Run

Start a free AI Brand Visibility report and return it in ``pending``.  The report asks ChatGPT, Gemini and Perplexity the same question about the website and scores each answer. Poll ``GET /brand-visibility/runs/{run_id}`` for progress and the result; the run is kept in Redis for an hour and is not stored beyond that.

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


$apiInstance = new FlowHunt\Api\AmICitedFreeToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_brand_visibility_run_request = new \FlowHunt\Model\AmICitedBrandVisibilityRunRequest(); // \FlowHunt\Model\AmICitedBrandVisibilityRunRequest

try {
    $result = $apiInstance->startAmicitedBrandVisibilityRun($workspace_id, $am_i_cited_brand_visibility_run_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedFreeToolsApi->startAmicitedBrandVisibilityRun: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_brand_visibility_run_request** | [**\FlowHunt\Model\AmICitedBrandVisibilityRunRequest**](../Model/AmICitedBrandVisibilityRunRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedBrandVisibilityRunResponse**](../Model/AmICitedBrandVisibilityRunResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `startAmicitedLlmsTxtRun()`

```php
startAmicitedLlmsTxtRun($workspace_id, $am_i_cited_llms_txt_run_request): \FlowHunt\Model\AmICitedLlmsTxtRunResponse
```

Start Amicited Llms Txt Run

Start a free llms.txt generation and return it in ``pending``.  Reads the site's robots.txt/sitemap and writes the curated ``llms.txt`` an AI assistant is meant to read instead of crawling everything. Poll ``GET /llms-txt/runs/{run_id}``; the run is kept in Redis for an hour and is not stored beyond that.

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


$apiInstance = new FlowHunt\Api\AmICitedFreeToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_llms_txt_run_request = new \FlowHunt\Model\AmICitedLlmsTxtRunRequest(); // \FlowHunt\Model\AmICitedLlmsTxtRunRequest

try {
    $result = $apiInstance->startAmicitedLlmsTxtRun($workspace_id, $am_i_cited_llms_txt_run_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedFreeToolsApi->startAmicitedLlmsTxtRun: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_llms_txt_run_request** | [**\FlowHunt\Model\AmICitedLlmsTxtRunRequest**](../Model/AmICitedLlmsTxtRunRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedLlmsTxtRunResponse**](../Model/AmICitedLlmsTxtRunResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `startAmicitedQueryFanoutRun()`

```php
startAmicitedQueryFanoutRun($workspace_id, $am_i_cited_query_fan_out_run_request): \FlowHunt\Model\AmICitedQueryFanOutRunResponse
```

Start Amicited Query Fanout Run

Start a free ChatGPT Query Fan-Out and return it in ``pending``.  Expands one seed query into the sub-queries an AI assistant would run behind it, each tagged with a category. Poll ``GET /query-fanout/runs/{run_id}``; the run is kept in Redis for an hour and is not stored beyond that.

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


$apiInstance = new FlowHunt\Api\AmICitedFreeToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_query_fan_out_run_request = new \FlowHunt\Model\AmICitedQueryFanOutRunRequest(); // \FlowHunt\Model\AmICitedQueryFanOutRunRequest

try {
    $result = $apiInstance->startAmicitedQueryFanoutRun($workspace_id, $am_i_cited_query_fan_out_run_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedFreeToolsApi->startAmicitedQueryFanoutRun: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_query_fan_out_run_request** | [**\FlowHunt\Model\AmICitedQueryFanOutRunRequest**](../Model/AmICitedQueryFanOutRunRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedQueryFanOutRunResponse**](../Model/AmICitedQueryFanOutRunResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `startAmicitedSiteHealthRun()`

```php
startAmicitedSiteHealthRun($workspace_id, $am_i_cited_site_health_run_request): \FlowHunt\Model\AmICitedSiteHealthRunResponse
```

Start Amicited Site Health Run

Start a free Website Health Check and return it in ``pending``.  Measures speed, crawlability, AI readability and reliability from a small page sample, robots.txt, sitemap.xml, llms.txt and Chrome UX Report field data, then scores the site and ranks the fixes worth doing first. Poll ``GET /site-health/runs/{run_id}``; the run is kept in Redis for an hour and is not stored beyond that.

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


$apiInstance = new FlowHunt\Api\AmICitedFreeToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_site_health_run_request = new \FlowHunt\Model\AmICitedSiteHealthRunRequest(); // \FlowHunt\Model\AmICitedSiteHealthRunRequest

try {
    $result = $apiInstance->startAmicitedSiteHealthRun($workspace_id, $am_i_cited_site_health_run_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedFreeToolsApi->startAmicitedSiteHealthRun: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_site_health_run_request** | [**\FlowHunt\Model\AmICitedSiteHealthRunRequest**](../Model/AmICitedSiteHealthRunRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedSiteHealthRunResponse**](../Model/AmICitedSiteHealthRunResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `startAmicitedWatermarkDetectionRun()`

```php
startAmicitedWatermarkDetectionRun($workspace_id, $am_i_cited_watermark_run_request): \FlowHunt\Model\AmICitedWatermarkDetectionRunResponse
```

Start Amicited Watermark Detection Run

Start detector-scoped text watermark verification.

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


$apiInstance = new FlowHunt\Api\AmICitedFreeToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_watermark_run_request = new \FlowHunt\Model\AmICitedWatermarkRunRequest(); // \FlowHunt\Model\AmICitedWatermarkRunRequest

try {
    $result = $apiInstance->startAmicitedWatermarkDetectionRun($workspace_id, $am_i_cited_watermark_run_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedFreeToolsApi->startAmicitedWatermarkDetectionRun: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_watermark_run_request** | [**\FlowHunt\Model\AmICitedWatermarkRunRequest**](../Model/AmICitedWatermarkRunRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedWatermarkDetectionRunResponse**](../Model/AmICitedWatermarkDetectionRunResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `startAmicitedWatermarkRemovalRun()`

```php
startAmicitedWatermarkRemovalRun($workspace_id, $am_i_cited_watermark_run_request): \FlowHunt\Model\AmICitedWatermarkRemovalRunResponse
```

Start Amicited Watermark Removal Run

Start a server-configured, reviewable semantic transformation.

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


$apiInstance = new FlowHunt\Api\AmICitedFreeToolsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_watermark_run_request = new \FlowHunt\Model\AmICitedWatermarkRunRequest(); // \FlowHunt\Model\AmICitedWatermarkRunRequest

try {
    $result = $apiInstance->startAmicitedWatermarkRemovalRun($workspace_id, $am_i_cited_watermark_run_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedFreeToolsApi->startAmicitedWatermarkRemovalRun: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_watermark_run_request** | [**\FlowHunt\Model\AmICitedWatermarkRunRequest**](../Model/AmICitedWatermarkRunRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedWatermarkRemovalRunResponse**](../Model/AmICitedWatermarkRemovalRunResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
