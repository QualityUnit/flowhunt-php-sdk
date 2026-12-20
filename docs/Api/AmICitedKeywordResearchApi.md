# FlowHunt\AmICitedKeywordResearchApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getKeywordResearchHistoryItem()**](AmICitedKeywordResearchApi.md#getKeywordResearchHistoryItem) | **GET** /v2/amicited/keyword-research/history/{search_id} | Get Keyword Research History Item |
| [**listKeywordResearchHistory()**](AmICitedKeywordResearchApi.md#listKeywordResearchHistory) | **GET** /v2/amicited/keyword-research/history | List Keyword Research History |
| [**searchKeywords()**](AmICitedKeywordResearchApi.md#searchKeywords) | **POST** /v2/amicited/keyword-research/search | Search Keywords |
| [**suggestSeedKeywords()**](AmICitedKeywordResearchApi.md#suggestSeedKeywords) | **POST** /v2/amicited/keyword-research/seed-suggestions | Suggest Seed Keywords |


## `getKeywordResearchHistoryItem()`

```php
getKeywordResearchHistoryItem($search_id, $workspace_id, $domain_id): \FlowHunt\Model\KeywordResearchResultResponse
```

Get Keyword Research History Item

Return one of the caller's past searches with its rows.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordResearchApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$search_id = 'search_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string

try {
    $result = $apiInstance->getKeywordResearchHistoryItem($search_id, $workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordResearchApi->getKeywordResearchHistoryItem: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **search_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\KeywordResearchResultResponse**](../Model/KeywordResearchResultResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listKeywordResearchHistory()`

```php
listKeywordResearchHistory($workspace_id, $domain_id): \FlowHunt\Model\KeywordResearchHistoryResponse
```

List Keyword Research History

Return the caller's latest searches on the domain.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordResearchApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string

try {
    $result = $apiInstance->listKeywordResearchHistory($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordResearchApi->listKeywordResearchHistory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\KeywordResearchHistoryResponse**](../Model/KeywordResearchHistoryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchKeywords()`

```php
searchKeywords($keyword_research_search_request): \FlowHunt\Model\KeywordResearchResultResponse
```

Search Keywords

Return related keywords with volume, difficulty, CPC and bids.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordResearchApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$keyword_research_search_request = new \FlowHunt\Model\KeywordResearchSearchRequest(); // \FlowHunt\Model\KeywordResearchSearchRequest

try {
    $result = $apiInstance->searchKeywords($keyword_research_search_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordResearchApi->searchKeywords: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyword_research_search_request** | [**\FlowHunt\Model\KeywordResearchSearchRequest**](../Model/KeywordResearchSearchRequest.md)|  | |

### Return type

[**\FlowHunt\Model\KeywordResearchResultResponse**](../Model/KeywordResearchResultResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `suggestSeedKeywords()`

```php
suggestSeedKeywords($keyword_seed_suggestions_request): \FlowHunt\Model\KeywordSeedSuggestions
```

Suggest Seed Keywords

Return up to 20 AI-suggested seed keywords for a topic.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordResearchApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$keyword_seed_suggestions_request = new \FlowHunt\Model\KeywordSeedSuggestionsRequest(); // \FlowHunt\Model\KeywordSeedSuggestionsRequest

try {
    $result = $apiInstance->suggestSeedKeywords($keyword_seed_suggestions_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordResearchApi->suggestSeedKeywords: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyword_seed_suggestions_request** | [**\FlowHunt\Model\KeywordSeedSuggestionsRequest**](../Model/KeywordSeedSuggestionsRequest.md)|  | |

### Return type

[**\FlowHunt\Model\KeywordSeedSuggestions**](../Model/KeywordSeedSuggestions.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
