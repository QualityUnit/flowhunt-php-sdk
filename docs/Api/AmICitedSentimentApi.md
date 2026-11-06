# FlowHunt\AmICitedSentimentApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getSentiment()**](AmICitedSentimentApi.md#getSentiment) | **GET** /v2/amicited/analytics/sentiment | Get Sentiment |
| [**getSentimentAnswer()**](AmICitedSentimentApi.md#getSentimentAnswer) | **GET** /v2/amicited/analytics/sentiment/answer | Get Sentiment Answer |
| [**getSentimentMentions()**](AmICitedSentimentApi.md#getSentimentMentions) | **GET** /v2/amicited/analytics/sentiment/mentions | Get Sentiment Mentions |


## `getSentiment()`

```php
getSentiment($workspace_id, $domain_id, $days, $start_date, $end_date, $provider, $country, $tag_id): \FlowHunt\Model\AmICitedSentimentResponse
```

Get Sentiment

The Sentiment report: how favourably AI answers treat the domain's brand against the other brands they name, with share of voice beside sentiment per brand, the daily trend and the split by AI engine.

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


$apiInstance = new FlowHunt\Api\AmICitedSentimentApi(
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
$provider = 'provider_example'; // string | Restrict every figure to one AI engine (e.g. 'chatgpt', 'google_ai_overview'). Omit for all engines.
$country = 'country_example'; // string | Restrict results to a single tracking country (ISO alpha-2, e.g. 'US', 'DE'). Omit for all countries.
$tag_id = 'tag_id_example'; // string | Restrict results to prompts assigned to this tag. Omit for all tagged and untagged prompts.

try {
    $result = $apiInstance->getSentiment($workspace_id, $domain_id, $days, $start_date, $end_date, $provider, $country, $tag_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSentimentApi->getSentiment: ', $e->getMessage(), PHP_EOL;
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
| **provider** | **string**| Restrict every figure to one AI engine (e.g. &#39;chatgpt&#39;, &#39;google_ai_overview&#39;). Omit for all engines. | [optional] |
| **country** | **string**| Restrict results to a single tracking country (ISO alpha-2, e.g. &#39;US&#39;, &#39;DE&#39;). Omit for all countries. | [optional] |
| **tag_id** | **string**| Restrict results to prompts assigned to this tag. Omit for all tagged and untagged prompts. | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedSentimentResponse**](../Model/AmICitedSentimentResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSentimentAnswer()`

```php
getSentimentAnswer($workspace_id, $domain_id, $response_id, $days, $start_date, $end_date): \FlowHunt\Model\AmICitedSentimentAnswerResponse
```

Get Sentiment Answer

One AI answer in full, with every brand it named and each one's score.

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


$apiInstance = new FlowHunt\Api\AmICitedSentimentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain to report on
$response_id = 'response_id_example'; // string | The answer a mention row points at.
$days = 30; // int | Window size ending today (UTC).
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of a custom range (UTC). With end_date, overrides days.
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of a custom range, inclusive (UTC).

try {
    $result = $apiInstance->getSentimentAnswer($workspace_id, $domain_id, $response_id, $days, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSentimentApi->getSentimentAnswer: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain to report on | |
| **response_id** | **string**| The answer a mention row points at. | |
| **days** | **int**| Window size ending today (UTC). | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day of a custom range (UTC). With end_date, overrides days. | [optional] |
| **end_date** | **\DateTime**| Last day of a custom range, inclusive (UTC). | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedSentimentAnswerResponse**](../Model/AmICitedSentimentAnswerResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSentimentMentions()`

```php
getSentimentMentions($workspace_id, $domain_id, $days, $start_date, $end_date, $provider, $country, $tag_id, $brand, $limit, $offset): \FlowHunt\Model\AmICitedSentimentMentionsResponse
```

Get Sentiment Mentions

The scored brand mentions, lowest score first, each with the sentence of the answer that named the brand.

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


$apiInstance = new FlowHunt\Api\AmICitedSentimentApi(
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
$provider = 'provider_example'; // string | Restrict every figure to one AI engine (e.g. 'chatgpt', 'google_ai_overview'). Omit for all engines.
$country = 'country_example'; // string | Restrict results to a single tracking country (ISO alpha-2, e.g. 'US', 'DE'). Omit for all countries.
$tag_id = 'tag_id_example'; // string | Restrict results to prompts assigned to this tag. Omit for all tagged and untagged prompts.
$brand = 'brand_example'; // string | One brand's normalized key, as the report's brand rows carry it. Omit for every brand.
$limit = 25; // int | Rows per page.
$offset = 0; // int | Rows to skip.

try {
    $result = $apiInstance->getSentimentMentions($workspace_id, $domain_id, $days, $start_date, $end_date, $provider, $country, $tag_id, $brand, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSentimentApi->getSentimentMentions: ', $e->getMessage(), PHP_EOL;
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
| **provider** | **string**| Restrict every figure to one AI engine (e.g. &#39;chatgpt&#39;, &#39;google_ai_overview&#39;). Omit for all engines. | [optional] |
| **country** | **string**| Restrict results to a single tracking country (ISO alpha-2, e.g. &#39;US&#39;, &#39;DE&#39;). Omit for all countries. | [optional] |
| **tag_id** | **string**| Restrict results to prompts assigned to this tag. Omit for all tagged and untagged prompts. | [optional] |
| **brand** | **string**| One brand&#39;s normalized key, as the report&#39;s brand rows carry it. Omit for every brand. | [optional] |
| **limit** | **int**| Rows per page. | [optional] [default to 25] |
| **offset** | **int**| Rows to skip. | [optional] [default to 0] |

### Return type

[**\FlowHunt\Model\AmICitedSentimentMentionsResponse**](../Model/AmICitedSentimentMentionsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
