# FlowHunt\AmICitedContentScoresApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**exportContentScore()**](AmICitedContentScoresApi.md#exportContentScore) | **GET** /v2/amicited/domains/{domain_id}/content-scores/{score_id}/export | Export Content Score |
| [**getContentScore()**](AmICitedContentScoresApi.md#getContentScore) | **GET** /v2/amicited/domains/{domain_id}/content-scores/{score_id} | Get Content Score |
| [**getContentScoreSignals()**](AmICitedContentScoresApi.md#getContentScoreSignals) | **GET** /v2/amicited/domains/{domain_id}/content-scores/{score_id}/signals | Get Content Score Signals |
| [**listContentScores()**](AmICitedContentScoresApi.md#listContentScores) | **GET** /v2/amicited/domains/{domain_id}/content-scores | List Content Scores |
| [**requestContentScore()**](AmICitedContentScoresApi.md#requestContentScore) | **POST** /v2/amicited/domains/{domain_id}/content-scores | Request Content Score |


## `exportContentScore()`

```php
exportContentScore($domain_id, $score_id, $workspace_id, $format)
```

Export Content Score

Download a finished score as Markdown or PDF.  Filenames follow the article export: RFC 5987 ``filename*`` for non-ASCII keywords, with an ASCII ``filename`` fallback that keeps the extension.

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


$apiInstance = new FlowHunt\Api\AmICitedContentScoresApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$score_id = 'score_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$format = new \FlowHunt\Model\\FlowHunt\Model\ContentScoreExportFormat(); // \FlowHunt\Model\ContentScoreExportFormat | Export format: markdown or pdf

try {
    $apiInstance->exportContentScore($domain_id, $score_id, $workspace_id, $format);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedContentScoresApi->exportContentScore: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **score_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **format** | [**\FlowHunt\Model\ContentScoreExportFormat**](../Model/.md)| Export format: markdown or pdf | |

### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getContentScore()`

```php
getContentScore($domain_id, $score_id, $workspace_id, $include_signal_comparison): \FlowHunt\Model\ContentScoreSchema
```

Get Content Score

One score and, once finished, its result.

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


$apiInstance = new FlowHunt\Api\AmICitedContentScoresApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$score_id = 'score_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$include_signal_comparison = true; // bool

try {
    $result = $apiInstance->getContentScore($domain_id, $score_id, $workspace_id, $include_signal_comparison);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedContentScoresApi->getContentScore: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **score_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **include_signal_comparison** | **bool**|  | [optional] [default to true] |

### Return type

[**\FlowHunt\Model\ContentScoreSchema**](../Model/ContentScoreSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getContentScoreSignals()`

```php
getContentScoreSignals($domain_id, $score_id, $workspace_id, $limit, $offset): \FlowHunt\Model\ContentScoreSignalsResponse
```

Get Content Score Signals

Read explained scoring signals in pages, preserving source/value alignment.  Consumer: the read-only get_content_score_signals MCP tool. Dashboard consumers continue using the complete detail response by default.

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


$apiInstance = new FlowHunt\Api\AmICitedContentScoresApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$score_id = 'score_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$limit = 25; // int
$offset = 0; // int

try {
    $result = $apiInstance->getContentScoreSignals($domain_id, $score_id, $workspace_id, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedContentScoresApi->getContentScoreSignals: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **score_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **limit** | **int**|  | [optional] [default to 25] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\FlowHunt\Model\ContentScoreSignalsResponse**](../Model/ContentScoreSignalsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listContentScores()`

```php
listContentScores($domain_id, $workspace_id, $limit, $offset, $article_id): \FlowHunt\Model\ContentScoresResponse
```

List Content Scores

The domain's content scores, newest first.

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


$apiInstance = new FlowHunt\Api\AmICitedContentScoresApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$limit = 50; // int
$offset = 0; // int
$article_id = 'article_id_example'; // string | Only the scores of this article's text.

try {
    $result = $apiInstance->listContentScores($domain_id, $workspace_id, $limit, $offset, $article_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedContentScoresApi->listContentScores: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |
| **article_id** | **string**| Only the scores of this article&#39;s text. | [optional] |

### Return type

[**\FlowHunt\Model\ContentScoresResponse**](../Model/ContentScoresResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `requestContentScore()`

```php
requestContentScore($domain_id, $workspace_id, $content_score_request): \FlowHunt\Model\ContentScoreSchema
```

Request Content Score

Start scoring a page or draft; poll the returned score until it is done.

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


$apiInstance = new FlowHunt\Api\AmICitedContentScoresApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$content_score_request = new \FlowHunt\Model\ContentScoreRequest(); // \FlowHunt\Model\ContentScoreRequest

try {
    $result = $apiInstance->requestContentScore($domain_id, $workspace_id, $content_score_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedContentScoresApi->requestContentScore: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **content_score_request** | [**\FlowHunt\Model\ContentScoreRequest**](../Model/ContentScoreRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ContentScoreSchema**](../Model/ContentScoreSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
