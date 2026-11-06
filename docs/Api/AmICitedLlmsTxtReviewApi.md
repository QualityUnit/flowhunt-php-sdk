# FlowHunt\AmICitedLlmsTxtReviewApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getLlmsReviewComparison()**](AmICitedLlmsTxtReviewApi.md#getLlmsReviewComparison) | **GET** /v2/amicited/domains/{domain_id}/llms-review/comparison | Get Llms Review Comparison |
| [**getLlmsReviewLatest()**](AmICitedLlmsTxtReviewApi.md#getLlmsReviewLatest) | **GET** /v2/amicited/domains/{domain_id}/llms-review/latest | Get Llms Review Latest |
| [**regenerateLlmsReview()**](AmICitedLlmsTxtReviewApi.md#regenerateLlmsReview) | **POST** /v2/amicited/domains/{domain_id}/llms-review/regenerate | Regenerate Llms Review |
| [**reprocessCompetitorLlmsReviews()**](AmICitedLlmsTxtReviewApi.md#reprocessCompetitorLlmsReviews) | **POST** /v2/amicited/domains/{domain_id}/llms-review/reprocess-competitors | Reprocess Competitor Llms Reviews |


## `getLlmsReviewComparison()`

```php
getLlmsReviewComparison($domain_id, $workspace_id): \FlowHunt\Model\LlmsReviewComparisonResponse
```

Get Llms Review Comparison

Compare the domain's llms.txt score against its competitors'.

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


$apiInstance = new FlowHunt\Api\AmICitedLlmsTxtReviewApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getLlmsReviewComparison($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLlmsTxtReviewApi->getLlmsReviewComparison: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\LlmsReviewComparisonResponse**](../Model/LlmsReviewComparisonResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getLlmsReviewLatest()`

```php
getLlmsReviewLatest($domain_id, $workspace_id): \FlowHunt\Model\LlmsReviewReportResponse
```

Get Llms Review Latest

Return the most-recent llms.txt review for a domain.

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


$apiInstance = new FlowHunt\Api\AmICitedLlmsTxtReviewApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getLlmsReviewLatest($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLlmsTxtReviewApi->getLlmsReviewLatest: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\LlmsReviewReportResponse**](../Model/LlmsReviewReportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `regenerateLlmsReview()`

```php
regenerateLlmsReview($domain_id, $workspace_id): \FlowHunt\Model\LlmsReviewReportResponse
```

Regenerate Llms Review

Fetch ``/llms.txt``, re-run validation, and return the fresh report.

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


$apiInstance = new FlowHunt\Api\AmICitedLlmsTxtReviewApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->regenerateLlmsReview($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLlmsTxtReviewApi->regenerateLlmsReview: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\LlmsReviewReportResponse**](../Model/LlmsReviewReportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `reprocessCompetitorLlmsReviews()`

```php
reprocessCompetitorLlmsReviews($domain_id, $workspace_id): \FlowHunt\Model\LlmsReviewReprocessResponse
```

Reprocess Competitor Llms Reviews

Re-run the llms.txt review for every competitor of the domain.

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


$apiInstance = new FlowHunt\Api\AmICitedLlmsTxtReviewApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->reprocessCompetitorLlmsReviews($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLlmsTxtReviewApi->reprocessCompetitorLlmsReviews: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\LlmsReviewReprocessResponse**](../Model/LlmsReviewReprocessResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
