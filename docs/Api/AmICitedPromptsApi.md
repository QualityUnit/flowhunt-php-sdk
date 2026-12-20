# FlowHunt\AmICitedPromptsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**analyzeAmicitedPromptCoverageOwner()**](AmICitedPromptsApi.md#analyzeAmicitedPromptCoverageOwner) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/analyze-owner | Analyze Amicited Prompt Coverage Owner |
| [**clearAmicitedPromptCoverageOwner()**](AmICitedPromptsApi.md#clearAmicitedPromptCoverageOwner) | **DELETE** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/owner | Clear Amicited Prompt Coverage Owner |
| [**createAmicitedPrompt()**](AmICitedPromptsApi.md#createAmicitedPrompt) | **POST** /v2/amicited/prompts/ | Create Amicited Prompt |
| [**createAmicitedPromptsBulk()**](AmICitedPromptsApi.md#createAmicitedPromptsBulk) | **POST** /v2/amicited/prompts/bulk | Create Amicited Prompts Bulk |
| [**deleteAmicitedPrompt()**](AmICitedPromptsApi.md#deleteAmicitedPrompt) | **DELETE** /v2/amicited/domains/{domain_id}/prompts/{prompt_id} | Delete Amicited Prompt |
| [**deleteAmicitedPromptsBulk()**](AmICitedPromptsApi.md#deleteAmicitedPromptsBulk) | **POST** /v2/amicited/prompts/bulk-delete | Delete Amicited Prompts Bulk |
| [**exportAmicitedPrompt()**](AmICitedPromptsApi.md#exportAmicitedPrompt) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/export | Export Amicited Prompt |
| [**generateAmicitedPromptFanout()**](AmICitedPromptsApi.md#generateAmicitedPromptFanout) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/fan-out/generate | Generate Amicited Prompt Fanout |
| [**generateAmicitedPromptsFromUrl()**](AmICitedPromptsApi.md#generateAmicitedPromptsFromUrl) | **POST** /v2/amicited/prompts/generate-from-url | Generate Amicited Prompts From Url |
| [**getAmicitedPrompt()**](AmICitedPromptsApi.md#getAmicitedPrompt) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id} | Get Amicited Prompt |
| [**getAmicitedPromptCoverage()**](AmICitedPromptsApi.md#getAmicitedPromptCoverage) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage | Get Amicited Prompt Coverage |
| [**getAmicitedPromptFanout()**](AmICitedPromptsApi.md#getAmicitedPromptFanout) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/fan-out | Get Amicited Prompt Fanout |
| [**getAmicitedPromptFanoutHistory()**](AmICitedPromptsApi.md#getAmicitedPromptFanoutHistory) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/fan-out/history | Get Amicited Prompt Fanout History |
| [**getAmicitedPromptMonitoringForecast()**](AmICitedPromptsApi.md#getAmicitedPromptMonitoringForecast) | **GET** /v2/amicited/prompts/monitoring/forecast | Get Amicited Prompt Monitoring Forecast |
| [**getAmicitedPromptsCsvExportStatus()**](AmICitedPromptsApi.md#getAmicitedPromptsCsvExportStatus) | **GET** /v2/amicited/prompts/export-csv/{task_id} | Get Amicited Prompts Csv Export Status |
| [**listAmicitedPromptArticles()**](AmICitedPromptsApi.md#listAmicitedPromptArticles) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/articles | List Amicited Prompt Articles |
| [**listAmicitedPromptFanoutSuggestions()**](AmICitedPromptsApi.md#listAmicitedPromptFanoutSuggestions) | **GET** /v2/amicited/domains/{domain_id}/prompts/fan-out-suggestions | List Amicited Prompt Fanout Suggestions |
| [**listAmicitedPrompts()**](AmICitedPromptsApi.md#listAmicitedPrompts) | **GET** /v2/amicited/prompts/ | List Amicited Prompts |
| [**listAmicitedProviders()**](AmICitedPromptsApi.md#listAmicitedProviders) | **GET** /v2/amicited/prompts/providers | List Amicited Providers |
| [**lookupAmicitedPrompts()**](AmICitedPromptsApi.md#lookupAmicitedPrompts) | **POST** /v2/amicited/prompts/bulk-lookup | Lookup Amicited Prompts |
| [**previewAmicitedPromptMonitoringChange()**](AmICitedPromptsApi.md#previewAmicitedPromptMonitoringChange) | **POST** /v2/amicited/prompts/monitoring/forecast | Preview Amicited Prompt Monitoring Change |
| [**recomputeAmicitedPromptCoverage()**](AmICitedPromptsApi.md#recomputeAmicitedPromptCoverage) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/recompute | Recompute Amicited Prompt Coverage |
| [**reprocessAmicitedPrompt()**](AmICitedPromptsApi.md#reprocessAmicitedPrompt) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/reprocess | Reprocess Amicited Prompt |
| [**reprocessAmicitedPromptsBulk()**](AmICitedPromptsApi.md#reprocessAmicitedPromptsBulk) | **POST** /v2/amicited/prompts/bulk-reprocess | Reprocess Amicited Prompts Bulk |
| [**setAmicitedPromptCoverageOwner()**](AmICitedPromptsApi.md#setAmicitedPromptCoverageOwner) | **PUT** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/owner | Set Amicited Prompt Coverage Owner |
| [**setAmicitedPromptsCountryBulk()**](AmICitedPromptsApi.md#setAmicitedPromptsCountryBulk) | **POST** /v2/amicited/prompts/bulk-country | Set Amicited Prompts Country Bulk |
| [**setAmicitedPromptsProvidersBulk()**](AmICitedPromptsApi.md#setAmicitedPromptsProvidersBulk) | **POST** /v2/amicited/prompts/bulk-providers | Set Amicited Prompts Providers Bulk |
| [**setAmicitedPromptsScheduleBulk()**](AmICitedPromptsApi.md#setAmicitedPromptsScheduleBulk) | **POST** /v2/amicited/prompts/bulk-schedule | Set Amicited Prompts Schedule Bulk |
| [**setAmicitedPromptsTagBulk()**](AmICitedPromptsApi.md#setAmicitedPromptsTagBulk) | **POST** /v2/amicited/prompts/bulk-tag | Set Amicited Prompts Tag Bulk |
| [**startAmicitedPromptsCsvExport()**](AmICitedPromptsApi.md#startAmicitedPromptsCsvExport) | **POST** /v2/amicited/prompts/export-csv | Start Amicited Prompts Csv Export |
| [**updateAmicitedPrompt()**](AmICitedPromptsApi.md#updateAmicitedPrompt) | **PUT** /v2/amicited/domains/{domain_id}/prompts/{prompt_id} | Update Amicited Prompt |


## `analyzeAmicitedPromptCoverageOwner()`

```php
analyzeAmicitedPromptCoverageOwner($prompt_id, $domain_id, $workspace_id, $prompt_coverage_owner_request): \FlowHunt\Model\PromptCoverageAnalyzeOwnerResponse
```

Analyze Amicited Prompt Coverage Owner

Analyze, pin, and score one selected same-domain owner candidate.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$prompt_id = 'prompt_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$prompt_coverage_owner_request = new \FlowHunt\Model\PromptCoverageOwnerRequest(); // \FlowHunt\Model\PromptCoverageOwnerRequest

try {
    $result = $apiInstance->analyzeAmicitedPromptCoverageOwner($prompt_id, $domain_id, $workspace_id, $prompt_coverage_owner_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->analyzeAmicitedPromptCoverageOwner: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **prompt_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **prompt_coverage_owner_request** | [**\FlowHunt\Model\PromptCoverageOwnerRequest**](../Model/PromptCoverageOwnerRequest.md)|  | |

### Return type

[**\FlowHunt\Model\PromptCoverageAnalyzeOwnerResponse**](../Model/PromptCoverageAnalyzeOwnerResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `clearAmicitedPromptCoverageOwner()`

```php
clearAmicitedPromptCoverageOwner($prompt_id, $domain_id, $workspace_id): \FlowHunt\Model\PromptOwnerResponse
```

Clear Amicited Prompt Coverage Owner

Clear the pinned owner so the next recompute proposes one again.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$prompt_id = 'prompt_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->clearAmicitedPromptCoverageOwner($prompt_id, $domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->clearAmicitedPromptCoverageOwner: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **prompt_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\PromptOwnerResponse**](../Model/PromptOwnerResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createAmicitedPrompt()`

```php
createAmicitedPrompt($workspace_id, $am_i_cited_prompt_create_request): \FlowHunt\Model\AmICitedPromptResponse
```

Create Amicited Prompt

Create an AmICited prompt.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_prompt_create_request = new \FlowHunt\Model\AmICitedPromptCreateRequest(); // \FlowHunt\Model\AmICitedPromptCreateRequest

try {
    $result = $apiInstance->createAmicitedPrompt($workspace_id, $am_i_cited_prompt_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->createAmicitedPrompt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **am_i_cited_prompt_create_request** | [**\FlowHunt\Model\AmICitedPromptCreateRequest**](../Model/AmICitedPromptCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedPromptResponse**](../Model/AmICitedPromptResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createAmicitedPromptsBulk()`

```php
createAmicitedPromptsBulk($workspace_id, $am_i_cited_prompt_bulk_create_request): \FlowHunt\Model\AmICitedPromptResponse[]
```

Create Amicited Prompts Bulk

Bulk-create AmICited prompts.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_prompt_bulk_create_request = new \FlowHunt\Model\AmICitedPromptBulkCreateRequest(); // \FlowHunt\Model\AmICitedPromptBulkCreateRequest

try {
    $result = $apiInstance->createAmicitedPromptsBulk($workspace_id, $am_i_cited_prompt_bulk_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->createAmicitedPromptsBulk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **am_i_cited_prompt_bulk_create_request** | [**\FlowHunt\Model\AmICitedPromptBulkCreateRequest**](../Model/AmICitedPromptBulkCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedPromptResponse[]**](../Model/AmICitedPromptResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteAmicitedPrompt()`

```php
deleteAmicitedPrompt($prompt_id, $domain_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Amicited Prompt

Delete an AmICited prompt.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$prompt_id = 'prompt_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->deleteAmicitedPrompt($prompt_id, $domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->deleteAmicitedPrompt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **prompt_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\Completed**](../Model/Completed.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteAmicitedPromptsBulk()`

```php
deleteAmicitedPromptsBulk($workspace_id, $am_i_cited_prompt_bulk_delete_request): \FlowHunt\Model\AmICitedPromptBulkResultResponse
```

Delete Amicited Prompts Bulk

Delete many AmICited prompts at once (POST so the id list travels in the body). Returns the number of prompts actually removed.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_prompt_bulk_delete_request = new \FlowHunt\Model\AmICitedPromptBulkDeleteRequest(); // \FlowHunt\Model\AmICitedPromptBulkDeleteRequest

try {
    $result = $apiInstance->deleteAmicitedPromptsBulk($workspace_id, $am_i_cited_prompt_bulk_delete_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->deleteAmicitedPromptsBulk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **am_i_cited_prompt_bulk_delete_request** | [**\FlowHunt\Model\AmICitedPromptBulkDeleteRequest**](../Model/AmICitedPromptBulkDeleteRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedPromptBulkResultResponse**](../Model/AmICitedPromptBulkResultResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `exportAmicitedPrompt()`

```php
exportAmicitedPrompt($prompt_id, $domain_id, $workspace_id, $days, $start_date, $end_date): \FlowHunt\Model\AmICitedPromptExportResponse
```

Export Amicited Prompt

Return the prompt's provider-response report as Markdown.  Single source of truth for the export document: the same server-side renderer builds the report shown in the prompt-detail Export dialog and the input document for AI Article generation.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$prompt_id = 'prompt_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$days = 30; // int
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime

try {
    $result = $apiInstance->exportAmicitedPrompt($prompt_id, $domain_id, $workspace_id, $days, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->exportAmicitedPrompt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **prompt_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **days** | **int**|  | [optional] [default to 30] |
| **start_date** | **\DateTime**|  | [optional] |
| **end_date** | **\DateTime**|  | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedPromptExportResponse**](../Model/AmICitedPromptExportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `generateAmicitedPromptFanout()`

```php
generateAmicitedPromptFanout($prompt_id, $domain_id, $workspace_id, $am_i_cited_fan_out_generate_request): \FlowHunt\Model\AmICitedFanOutGenerateResponse
```

Generate Amicited Prompt Fanout

Enqueue async (re)generation of the prompt's fan-out queries.  Returns 202 immediately; generation runs in a singleton Celery task so the request never blocks on the LLM flow. ``regenerate=true`` drops the existing fan-out and rebuilds it; the default is a no-op when fan-out already exists.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$prompt_id = 'prompt_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_fan_out_generate_request = new \FlowHunt\Model\AmICitedFanOutGenerateRequest(); // \FlowHunt\Model\AmICitedFanOutGenerateRequest

try {
    $result = $apiInstance->generateAmicitedPromptFanout($prompt_id, $domain_id, $workspace_id, $am_i_cited_fan_out_generate_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->generateAmicitedPromptFanout: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **prompt_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **am_i_cited_fan_out_generate_request** | [**\FlowHunt\Model\AmICitedFanOutGenerateRequest**](../Model/AmICitedFanOutGenerateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedFanOutGenerateResponse**](../Model/AmICitedFanOutGenerateResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `generateAmicitedPromptsFromUrl()`

```php
generateAmicitedPromptsFromUrl($workspace_id, $am_i_cited_prompt_generate_request): \FlowHunt\Model\AmICitedPromptSuggestionsResponse
```

Generate Amicited Prompts From Url

Generate prompt suggestions from a page's HTML (not persisted).  On any fetch/model failure we return 502 so the client can fall back to manual prompt entry.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_prompt_generate_request = new \FlowHunt\Model\AmICitedPromptGenerateRequest(); // \FlowHunt\Model\AmICitedPromptGenerateRequest

try {
    $result = $apiInstance->generateAmicitedPromptsFromUrl($workspace_id, $am_i_cited_prompt_generate_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->generateAmicitedPromptsFromUrl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **am_i_cited_prompt_generate_request** | [**\FlowHunt\Model\AmICitedPromptGenerateRequest**](../Model/AmICitedPromptGenerateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedPromptSuggestionsResponse**](../Model/AmICitedPromptSuggestionsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAmicitedPrompt()`

```php
getAmicitedPrompt($prompt_id, $domain_id, $workspace_id): \FlowHunt\Model\AmICitedPromptResponse
```

Get Amicited Prompt

Get a single AmICited prompt by ID.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$prompt_id = 'prompt_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getAmicitedPrompt($prompt_id, $domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->getAmicitedPrompt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **prompt_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\AmICitedPromptResponse**](../Model/AmICitedPromptResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAmicitedPromptCoverage()`

```php
getAmicitedPromptCoverage($prompt_id, $domain_id, $workspace_id, $days, $start_date, $end_date): \FlowHunt\Model\PromptCoverageResponse
```

Get Amicited Prompt Coverage

Return the prompt's owning page and per-sub-question coverage (#7665).  Reads stored semantic coverage plus cached organic query/page metrics; it never embeds and never charges. ``is_stale`` tells the client whether the semantic verdict predates the prompt, fan-out, or scoring revision.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$prompt_id = 'prompt_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$days = 90; // int | Trailing window length for organic owner evidence; ignored when start_date is provided
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First UTC day for organic owner evidence; requires end_date and overrides days
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last UTC day for organic owner evidence; requires start_date

try {
    $result = $apiInstance->getAmicitedPromptCoverage($prompt_id, $domain_id, $workspace_id, $days, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->getAmicitedPromptCoverage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **prompt_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **days** | **int**| Trailing window length for organic owner evidence; ignored when start_date is provided | [optional] [default to 90] |
| **start_date** | **\DateTime**| First UTC day for organic owner evidence; requires end_date and overrides days | [optional] |
| **end_date** | **\DateTime**| Last UTC day for organic owner evidence; requires start_date | [optional] |

### Return type

[**\FlowHunt\Model\PromptCoverageResponse**](../Model/PromptCoverageResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAmicitedPromptFanout()`

```php
getAmicitedPromptFanout($prompt_id, $domain_id, $workspace_id): \FlowHunt\Model\AmICitedFanOutResponse
```

Get Amicited Prompt Fanout

Return the prompt's fan-out queries and last-generated timestamp.  ``generated_at`` is null and ``queries`` empty until the fan-out has been generated (manually or after the prompt's providers finish).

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$prompt_id = 'prompt_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getAmicitedPromptFanout($prompt_id, $domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->getAmicitedPromptFanout: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **prompt_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\AmICitedFanOutResponse**](../Model/AmICitedFanOutResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAmicitedPromptFanoutHistory()`

```php
getAmicitedPromptFanoutHistory($prompt_id, $domain_id, $workspace_id, $days, $start_date, $end_date): \FlowHunt\Model\AmICitedFanOutHistoryResponse
```

Get Amicited Prompt Fanout History

Return how the prompt's fan-out queries moved over the selected window.  Built from the append-only fan-out records written on every scrape, so it shows sub-queries the engines have started or stopped running — which the current-set endpoint above cannot. ``queries`` is empty (not an error) for a prompt no LLM-Scraper engine has scraped in the window.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$prompt_id = 'prompt_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$days = 30; // int | Window length in days; ignored when start_date and end_date are given
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day (UTC) of a custom range; needs end_date
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day (UTC) of a custom range of at most 3660 days; overrides days

try {
    $result = $apiInstance->getAmicitedPromptFanoutHistory($prompt_id, $domain_id, $workspace_id, $days, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->getAmicitedPromptFanoutHistory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **prompt_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **days** | **int**| Window length in days; ignored when start_date and end_date are given | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day (UTC) of a custom range; needs end_date | [optional] |
| **end_date** | **\DateTime**| Last day (UTC) of a custom range of at most 3660 days; overrides days | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedFanOutHistoryResponse**](../Model/AmICitedFanOutHistoryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAmicitedPromptMonitoringForecast()`

```php
getAmicitedPromptMonitoringForecast($workspace_id, $domain_id, $limit, $offset, $sort, $order): \FlowHunt\Model\AmICitedMonitoringForecastResponse
```

Get Amicited Prompt Monitoring Forecast

Forecast prompt response usage from the real scheduler cadence.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$limit = 50; // int
$offset = 0; // int
$sort = 'estimated_monthly_responses'; // string
$order = 'desc'; // string

try {
    $result = $apiInstance->getAmicitedPromptMonitoringForecast($workspace_id, $domain_id, $limit, $offset, $sort, $order);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->getAmicitedPromptMonitoringForecast: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | [optional] |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |
| **sort** | **string**|  | [optional] [default to &#39;estimated_monthly_responses&#39;] |
| **order** | **string**|  | [optional] [default to &#39;desc&#39;] |

### Return type

[**\FlowHunt\Model\AmICitedMonitoringForecastResponse**](../Model/AmICitedMonitoringForecastResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAmicitedPromptsCsvExportStatus()`

```php
getAmicitedPromptsCsvExportStatus($task_id, $workspace_id, $domain_id): \FlowHunt\Model\TaskResponse
```

Get Amicited Prompts Csv Export Status

Poll a prompt CSV export task; returns the download URL once ready.  ``domain_id`` scopes the S3-key tenant check so a leaked task id cannot be polled against a different domain.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$task_id = 'task_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string | AmICited domain ID

try {
    $result = $apiInstance->getAmicitedPromptsCsvExportStatus($task_id, $workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->getAmicitedPromptsCsvExportStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **task_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**| AmICited domain ID | |

### Return type

[**\FlowHunt\Model\TaskResponse**](../Model/TaskResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAmicitedPromptArticles()`

```php
listAmicitedPromptArticles($prompt_id, $domain_id, $workspace_id): \FlowHunt\Model\AmICitedPromptArticlesResponse
```

List Amicited Prompt Articles

Return the articles generated from a tracked prompt (issue #6738).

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$prompt_id = 'prompt_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->listAmicitedPromptArticles($prompt_id, $domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->listAmicitedPromptArticles: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **prompt_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\AmICitedPromptArticlesResponse**](../Model/AmICitedPromptArticlesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAmicitedPromptFanoutSuggestions()`

```php
listAmicitedPromptFanoutSuggestions($domain_id, $workspace_id): \FlowHunt\Model\AmICitedPromptFanOutSuggestionsResponse
```

List Amicited Prompt Fanout Suggestions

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->listAmicitedPromptFanoutSuggestions($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->listAmicitedPromptFanoutSuggestions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\AmICitedPromptFanOutSuggestionsResponse**](../Model/AmICitedPromptFanOutSuggestionsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAmicitedPrompts()`

```php
listAmicitedPrompts($workspace_id, $domain_id, $tag_id, $search, $collector, $limit, $offset): \FlowHunt\Model\AmICitedPromptListResponse
```

List Amicited Prompts

List the workspace's AmICited prompts for a domain.  Pass ``search`` to filter by a case-insensitive substring of the prompt text — used by the article generator's prompt picker over large prompt sets.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string | AmICited domain ID
$tag_id = 'tag_id_example'; // string | Optional tag filter
$search = 'search_example'; // string | Case-insensitive substring match on prompt text
$collector = 'collector_example'; // string | Only prompts AmICited Desktop checks ('desktop') or the cloud checks ('cloud'). Omit for both. On prompts-metrics it narrows the rows, not the header stats.
$limit = 50; // int
$offset = 0; // int

try {
    $result = $apiInstance->listAmicitedPrompts($workspace_id, $domain_id, $tag_id, $search, $collector, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->listAmicitedPrompts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**| AmICited domain ID | |
| **tag_id** | **string**| Optional tag filter | [optional] |
| **search** | **string**| Case-insensitive substring match on prompt text | [optional] |
| **collector** | **string**| Only prompts AmICited Desktop checks (&#39;desktop&#39;) or the cloud checks (&#39;cloud&#39;). Omit for both. On prompts-metrics it narrows the rows, not the header stats. | [optional] |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\FlowHunt\Model\AmICitedPromptListResponse**](../Model/AmICitedPromptListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAmicitedProviders()`

```php
listAmicitedProviders($workspace_id): \FlowHunt\Model\AmICitedProviderListResponse
```

List Amicited Providers

Return the scraper-provider registry (slug + enabled flag).  Single source of truth for the \"providers\" multi-select in the Add / Edit prompt dialogs and the bulk-edit action; served straight from ``scraper_methods.yaml`` so shipping a new provider auto-appears in the UI. ``workspace_id`` is on the path for auth-context symmetry; the registry itself is workspace-independent.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->listAmicitedProviders($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->listAmicitedProviders: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\AmICitedProviderListResponse**](../Model/AmICitedProviderListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `lookupAmicitedPrompts()`

```php
lookupAmicitedPrompts($workspace_id, $am_i_cited_prompt_bulk_lookup_request): \FlowHunt\Model\AmICitedPromptListResponse
```

Lookup Amicited Prompts

Return which of the posted texts the domain already tracks as prompts.  A read, POSTed so the text list travels in the body like the other bulk endpoints. The reports that offer \"Track\" on their rows ask this instead of paging the prompt list, which only ever sees the newest page and so offers to track prompts the workspace already runs (issue #8732).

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_prompt_bulk_lookup_request = new \FlowHunt\Model\AmICitedPromptBulkLookupRequest(); // \FlowHunt\Model\AmICitedPromptBulkLookupRequest

try {
    $result = $apiInstance->lookupAmicitedPrompts($workspace_id, $am_i_cited_prompt_bulk_lookup_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->lookupAmicitedPrompts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **am_i_cited_prompt_bulk_lookup_request** | [**\FlowHunt\Model\AmICitedPromptBulkLookupRequest**](../Model/AmICitedPromptBulkLookupRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedPromptListResponse**](../Model/AmICitedPromptListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `previewAmicitedPromptMonitoringChange()`

```php
previewAmicitedPromptMonitoringChange($am_i_cited_monitoring_preview_request): \FlowHunt\Model\AmICitedMonitoringPreviewResponse
```

Preview Amicited Prompt Monitoring Change

Preview a monitoring change without saving or reserving quota.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$am_i_cited_monitoring_preview_request = new \FlowHunt\Model\AmICitedMonitoringPreviewRequest(); // \FlowHunt\Model\AmICitedMonitoringPreviewRequest

try {
    $result = $apiInstance->previewAmicitedPromptMonitoringChange($am_i_cited_monitoring_preview_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->previewAmicitedPromptMonitoringChange: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **am_i_cited_monitoring_preview_request** | [**\FlowHunt\Model\AmICitedMonitoringPreviewRequest**](../Model/AmICitedMonitoringPreviewRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedMonitoringPreviewResponse**](../Model/AmICitedMonitoringPreviewResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `recomputeAmicitedPromptCoverage()`

```php
recomputeAmicitedPromptCoverage($prompt_id, $domain_id, $workspace_id, $force): \FlowHunt\Model\PromptCoverageRecomputeResponse
```

Recompute Amicited Prompt Coverage

Re-score one prompt's ownership and fan-out coverage.  Scoped to a single prompt, and a no-op (``status=\"skipped\"``, no credits) when the prompt, its fan-out, the candidate pages' vectors, and the scoring revision are all unchanged since the last run.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$prompt_id = 'prompt_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$force = false; // bool | Re-score even when every input is already current

try {
    $result = $apiInstance->recomputeAmicitedPromptCoverage($prompt_id, $domain_id, $workspace_id, $force);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->recomputeAmicitedPromptCoverage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **prompt_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **force** | **bool**| Re-score even when every input is already current | [optional] [default to false] |

### Return type

[**\FlowHunt\Model\PromptCoverageRecomputeResponse**](../Model/PromptCoverageRecomputeResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `reprocessAmicitedPrompt()`

```php
reprocessAmicitedPrompt($prompt_id, $domain_id, $workspace_id): \FlowHunt\Model\AmICitedPromptReprocessResponse
```

Reprocess Amicited Prompt

Trigger an on-demand full reprocess of the prompt.  Runs the same pipeline the periodic scheduler runs for a due prompt: re-scrape every provider, after which the settle-windowed beats derive fan-out and rebuild the semantic map. Returns 202 immediately. A request while a run is already in flight is a no-op (``status=\"already_processing\"``) so repeated clicks never enqueue duplicate work.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$prompt_id = 'prompt_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->reprocessAmicitedPrompt($prompt_id, $domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->reprocessAmicitedPrompt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **prompt_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\AmICitedPromptReprocessResponse**](../Model/AmICitedPromptReprocessResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `reprocessAmicitedPromptsBulk()`

```php
reprocessAmicitedPromptsBulk($workspace_id, $am_i_cited_prompt_bulk_reprocess_request): \FlowHunt\Model\AmICitedPromptBulkReprocessResponse
```

Reprocess Amicited Prompts Bulk

Trigger an on-demand full reprocess of many AmICited prompts at once.  Runs the same pipeline as the single-prompt ``/{prompt_id}/reprocess`` for every selected prompt. Returns 202 immediately with how many runs were enqueued and how many prompts were skipped because a run was already in flight (or the id is not in this workspace + domain).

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_prompt_bulk_reprocess_request = new \FlowHunt\Model\AmICitedPromptBulkReprocessRequest(); // \FlowHunt\Model\AmICitedPromptBulkReprocessRequest

try {
    $result = $apiInstance->reprocessAmicitedPromptsBulk($workspace_id, $am_i_cited_prompt_bulk_reprocess_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->reprocessAmicitedPromptsBulk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **am_i_cited_prompt_bulk_reprocess_request** | [**\FlowHunt\Model\AmICitedPromptBulkReprocessRequest**](../Model/AmICitedPromptBulkReprocessRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedPromptBulkReprocessResponse**](../Model/AmICitedPromptBulkReprocessResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setAmicitedPromptCoverageOwner()`

```php
setAmicitedPromptCoverageOwner($prompt_id, $domain_id, $workspace_id, $prompt_coverage_owner_request): \FlowHunt\Model\PromptOwnerResponse
```

Set Amicited Prompt Coverage Owner

Analyze and pin the page that owns this prompt, then recompute coverage.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$prompt_id = 'prompt_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$prompt_coverage_owner_request = new \FlowHunt\Model\PromptCoverageOwnerRequest(); // \FlowHunt\Model\PromptCoverageOwnerRequest

try {
    $result = $apiInstance->setAmicitedPromptCoverageOwner($prompt_id, $domain_id, $workspace_id, $prompt_coverage_owner_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->setAmicitedPromptCoverageOwner: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **prompt_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **prompt_coverage_owner_request** | [**\FlowHunt\Model\PromptCoverageOwnerRequest**](../Model/PromptCoverageOwnerRequest.md)|  | |

### Return type

[**\FlowHunt\Model\PromptOwnerResponse**](../Model/PromptOwnerResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setAmicitedPromptsCountryBulk()`

```php
setAmicitedPromptsCountryBulk($workspace_id, $am_i_cited_prompt_bulk_country_request): \FlowHunt\Model\AmICitedPromptBulkCountryResponse
```

Set Amicited Prompts Country Bulk

Move many AmICited prompts to another tracking country. Prompts that already exist in that country are left in place and returned as skipped.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_prompt_bulk_country_request = new \FlowHunt\Model\AmICitedPromptBulkCountryRequest(); // \FlowHunt\Model\AmICitedPromptBulkCountryRequest

try {
    $result = $apiInstance->setAmicitedPromptsCountryBulk($workspace_id, $am_i_cited_prompt_bulk_country_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->setAmicitedPromptsCountryBulk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **am_i_cited_prompt_bulk_country_request** | [**\FlowHunt\Model\AmICitedPromptBulkCountryRequest**](../Model/AmICitedPromptBulkCountryRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedPromptBulkCountryResponse**](../Model/AmICitedPromptBulkCountryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setAmicitedPromptsProvidersBulk()`

```php
setAmicitedPromptsProvidersBulk($workspace_id, $am_i_cited_prompt_bulk_providers_request): \FlowHunt\Model\AmICitedPromptBulkResultResponse
```

Set Amicited Prompts Providers Bulk

Set the scraper-provider allow-list on many AmICited prompts at once.  ``providers=null`` clears the list (falls back to \"all currently enabled providers\"); an empty list is rejected. Returns the number of prompts actually updated.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_prompt_bulk_providers_request = new \FlowHunt\Model\AmICitedPromptBulkProvidersRequest(); // \FlowHunt\Model\AmICitedPromptBulkProvidersRequest

try {
    $result = $apiInstance->setAmicitedPromptsProvidersBulk($workspace_id, $am_i_cited_prompt_bulk_providers_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->setAmicitedPromptsProvidersBulk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **am_i_cited_prompt_bulk_providers_request** | [**\FlowHunt\Model\AmICitedPromptBulkProvidersRequest**](../Model/AmICitedPromptBulkProvidersRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedPromptBulkResultResponse**](../Model/AmICitedPromptBulkResultResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setAmicitedPromptsScheduleBulk()`

```php
setAmicitedPromptsScheduleBulk($workspace_id, $am_i_cited_prompt_bulk_schedule_request): \FlowHunt\Model\AmICitedPromptBulkResultResponse
```

Set Amicited Prompts Schedule Bulk

Set the scan schedule (how often the prompt is re-scanned) on many AmICited prompts at once. Returns the number of prompts actually updated.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_prompt_bulk_schedule_request = new \FlowHunt\Model\AmICitedPromptBulkScheduleRequest(); // \FlowHunt\Model\AmICitedPromptBulkScheduleRequest

try {
    $result = $apiInstance->setAmicitedPromptsScheduleBulk($workspace_id, $am_i_cited_prompt_bulk_schedule_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->setAmicitedPromptsScheduleBulk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **am_i_cited_prompt_bulk_schedule_request** | [**\FlowHunt\Model\AmICitedPromptBulkScheduleRequest**](../Model/AmICitedPromptBulkScheduleRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedPromptBulkResultResponse**](../Model/AmICitedPromptBulkResultResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setAmicitedPromptsTagBulk()`

```php
setAmicitedPromptsTagBulk($workspace_id, $am_i_cited_prompt_bulk_tag_request): \FlowHunt\Model\AmICitedPromptBulkResultResponse
```

Set Amicited Prompts Tag Bulk

Assign (or clear, with ``tag_id=null``) a tag on many AmICited prompts at once. Returns the number of prompts actually updated.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_prompt_bulk_tag_request = new \FlowHunt\Model\AmICitedPromptBulkTagRequest(); // \FlowHunt\Model\AmICitedPromptBulkTagRequest

try {
    $result = $apiInstance->setAmicitedPromptsTagBulk($workspace_id, $am_i_cited_prompt_bulk_tag_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->setAmicitedPromptsTagBulk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **am_i_cited_prompt_bulk_tag_request** | [**\FlowHunt\Model\AmICitedPromptBulkTagRequest**](../Model/AmICitedPromptBulkTagRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedPromptBulkResultResponse**](../Model/AmICitedPromptBulkResultResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `startAmicitedPromptsCsvExport()`

```php
startAmicitedPromptsCsvExport($workspace_id, $am_i_cited_prompt_export_csv_request): \FlowHunt\Model\TaskResponse
```

Start Amicited Prompts Csv Export

Start an async CSV export of the domain's tracked prompts.  Returns a task id the client polls at ``GET /export-csv/{task_id}``. The export streams only Postgres data (prompt fields + tag names) so it scales to large domains without expensive Elasticsearch reads. Optional ``tag_id``/``country``/``search`` filters mirror the dashboard view.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_prompt_export_csv_request = new \FlowHunt\Model\AmICitedPromptExportCsvRequest(); // \FlowHunt\Model\AmICitedPromptExportCsvRequest

try {
    $result = $apiInstance->startAmicitedPromptsCsvExport($workspace_id, $am_i_cited_prompt_export_csv_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->startAmicitedPromptsCsvExport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **am_i_cited_prompt_export_csv_request** | [**\FlowHunt\Model\AmICitedPromptExportCsvRequest**](../Model/AmICitedPromptExportCsvRequest.md)|  | |

### Return type

[**\FlowHunt\Model\TaskResponse**](../Model/TaskResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateAmicitedPrompt()`

```php
updateAmicitedPrompt($prompt_id, $domain_id, $workspace_id, $am_i_cited_prompt_update_request): \FlowHunt\Model\AmICitedPromptResponse
```

Update Amicited Prompt

Update an AmICited prompt.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$prompt_id = 'prompt_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_prompt_update_request = new \FlowHunt\Model\AmICitedPromptUpdateRequest(); // \FlowHunt\Model\AmICitedPromptUpdateRequest

try {
    $result = $apiInstance->updateAmicitedPrompt($prompt_id, $domain_id, $workspace_id, $am_i_cited_prompt_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptsApi->updateAmicitedPrompt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **prompt_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **am_i_cited_prompt_update_request** | [**\FlowHunt\Model\AmICitedPromptUpdateRequest**](../Model/AmICitedPromptUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedPromptResponse**](../Model/AmICitedPromptResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
