# FlowHunt\AmICitedKeywordPlannerApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**discoverKeywordIdeas()**](AmICitedKeywordPlannerApi.md#discoverKeywordIdeas) | **POST** /v2/amicited/keyword-planner/ideas | Discover Keyword Ideas |
| [**getKeywordPlannerDemand()**](AmICitedKeywordPlannerApi.md#getKeywordPlannerDemand) | **POST** /v2/amicited/keyword-planner/demand | Get Keyword Planner Demand |
| [**getKeywordPlannerStatus()**](AmICitedKeywordPlannerApi.md#getKeywordPlannerStatus) | **GET** /v2/amicited/keyword-planner/status | Get Keyword Planner Status |
| [**getPromptKeywordResearch()**](AmICitedKeywordPlannerApi.md#getPromptKeywordResearch) | **GET** /v2/amicited/keyword-planner/prompt-research | Get Prompt Keyword Research |
| [**researchPromptKeywords()**](AmICitedKeywordPlannerApi.md#researchPromptKeywords) | **POST** /v2/amicited/keyword-planner/prompt-research | Research Prompt Keywords |


## `discoverKeywordIdeas()`

```php
discoverKeywordIdeas($keyword_ideas_request): \FlowHunt\Model\KeywordIdeasPage
```

Discover Keyword Ideas

Return keyword ideas from seed keywords, a landing page, or both.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordPlannerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$keyword_ideas_request = new \FlowHunt\Model\KeywordIdeasRequest(); // \FlowHunt\Model\KeywordIdeasRequest

try {
    $result = $apiInstance->discoverKeywordIdeas($keyword_ideas_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordPlannerApi->discoverKeywordIdeas: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyword_ideas_request** | [**\FlowHunt\Model\KeywordIdeasRequest**](../Model/KeywordIdeasRequest.md)|  | |

### Return type

[**\FlowHunt\Model\KeywordIdeasPage**](../Model/KeywordIdeasPage.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getKeywordPlannerDemand()`

```php
getKeywordPlannerDemand($query_demand_request): \FlowHunt\Model\QueryDemandResult
```

Get Keyword Planner Demand

Return Planner search demand for selected queries.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordPlannerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$query_demand_request = new \FlowHunt\Model\QueryDemandRequest(); // \FlowHunt\Model\QueryDemandRequest

try {
    $result = $apiInstance->getKeywordPlannerDemand($query_demand_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordPlannerApi->getKeywordPlannerDemand: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **query_demand_request** | [**\FlowHunt\Model\QueryDemandRequest**](../Model/QueryDemandRequest.md)|  | |

### Return type

[**\FlowHunt\Model\QueryDemandResult**](../Model/QueryDemandResult.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getKeywordPlannerStatus()`

```php
getKeywordPlannerStatus($workspace_id, $domain_id): \FlowHunt\Model\PlannerStatus
```

Get Keyword Planner Status

Return whether the domain can use Keyword Planner, and today's usage.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordPlannerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string

try {
    $result = $apiInstance->getKeywordPlannerStatus($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordPlannerApi->getKeywordPlannerStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\PlannerStatus**](../Model/PlannerStatus.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPromptKeywordResearch()`

```php
getPromptKeywordResearch($workspace_id, $domain_id, $prompt_id): \FlowHunt\Model\PromptKeywordResearchView
```

Get Prompt Keyword Research

Return a prompt's stored Keyword Planner research, without calling Google.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordPlannerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$prompt_id = 'prompt_id_example'; // string

try {
    $result = $apiInstance->getPromptKeywordResearch($workspace_id, $domain_id, $prompt_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordPlannerApi->getPromptKeywordResearch: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **prompt_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\PromptKeywordResearchView**](../Model/PromptKeywordResearchView.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `researchPromptKeywords()`

```php
researchPromptKeywords($prompt_keyword_research_query): \FlowHunt\Model\PromptKeywordResearchView
```

Research Prompt Keywords

Research a prompt's keywords unless it was researched in the last 180 days.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordPlannerApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$prompt_keyword_research_query = new \FlowHunt\Model\PromptKeywordResearchQuery(); // \FlowHunt\Model\PromptKeywordResearchQuery

try {
    $result = $apiInstance->researchPromptKeywords($prompt_keyword_research_query);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordPlannerApi->researchPromptKeywords: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **prompt_keyword_research_query** | [**\FlowHunt\Model\PromptKeywordResearchQuery**](../Model/PromptKeywordResearchQuery.md)|  | |

### Return type

[**\FlowHunt\Model\PromptKeywordResearchView**](../Model/PromptKeywordResearchView.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
