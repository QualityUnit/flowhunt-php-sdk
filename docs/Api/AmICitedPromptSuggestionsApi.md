# FlowHunt\AmICitedPromptSuggestionsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**deleteAmicitedPromptSuggestion()**](AmICitedPromptSuggestionsApi.md#deleteAmicitedPromptSuggestion) | **DELETE** /v2/amicited/domains/{domain_id}/prompt-suggestions/{suggestion_id} | Delete Amicited Prompt Suggestion |
| [**listAmicitedPromptSuggestions()**](AmICitedPromptSuggestionsApi.md#listAmicitedPromptSuggestions) | **GET** /v2/amicited/prompt-suggestions | List Amicited Prompt Suggestions |
| [**recordAmicitedPromptSuggestion()**](AmICitedPromptSuggestionsApi.md#recordAmicitedPromptSuggestion) | **POST** /v2/amicited/prompt-suggestions/record | Record Amicited Prompt Suggestion |


## `deleteAmicitedPromptSuggestion()`

```php
deleteAmicitedPromptSuggestion($suggestion_id, $domain_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Amicited Prompt Suggestion

Delete an AmICited prompt suggestion.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptSuggestionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$suggestion_id = 'suggestion_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->deleteAmicitedPromptSuggestion($suggestion_id, $domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptSuggestionsApi->deleteAmicitedPromptSuggestion: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **suggestion_id** | **string**|  | |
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

## `listAmicitedPromptSuggestions()`

```php
listAmicitedPromptSuggestions($workspace_id, $domain_id, $source_type, $cursor_count, $cursor_id, $limit): \FlowHunt\Model\AmICitedPromptSuggestionListResponse
```

List Amicited Prompt Suggestions

List the AmICited prompt suggestions for a domain.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptSuggestionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string | AmICited domain to list suggestions for
$source_type = 'source_type_example'; // string | Filter by source_type (e.g. people_also_ask)
$cursor_count = 56; // int | Cursor: occurrence_count of the last item on the previous page
$cursor_id = 'cursor_id_example'; // string | Cursor: suggestion_id of the last item on the previous page
$limit = 50; // int

try {
    $result = $apiInstance->listAmicitedPromptSuggestions($workspace_id, $domain_id, $source_type, $cursor_count, $cursor_id, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptSuggestionsApi->listAmicitedPromptSuggestions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**| AmICited domain to list suggestions for | |
| **source_type** | **string**| Filter by source_type (e.g. people_also_ask) | [optional] |
| **cursor_count** | **int**| Cursor: occurrence_count of the last item on the previous page | [optional] |
| **cursor_id** | **string**| Cursor: suggestion_id of the last item on the previous page | [optional] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AmICitedPromptSuggestionListResponse**](../Model/AmICitedPromptSuggestionListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `recordAmicitedPromptSuggestion()`

```php
recordAmicitedPromptSuggestion($workspace_id, $domain_id, $am_i_cited_prompt_suggestion_record_request): \FlowHunt\Model\AmICitedPromptSuggestionResponse
```

Record Amicited Prompt Suggestion

Record an occurrence of an AmICited prompt suggestion.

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


$apiInstance = new FlowHunt\Api\AmICitedPromptSuggestionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string | AmICited domain the suggestion belongs to
$am_i_cited_prompt_suggestion_record_request = new \FlowHunt\Model\AmICitedPromptSuggestionRecordRequest(); // \FlowHunt\Model\AmICitedPromptSuggestionRecordRequest

try {
    $result = $apiInstance->recordAmicitedPromptSuggestion($workspace_id, $domain_id, $am_i_cited_prompt_suggestion_record_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPromptSuggestionsApi->recordAmicitedPromptSuggestion: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**| AmICited domain the suggestion belongs to | |
| **am_i_cited_prompt_suggestion_record_request** | [**\FlowHunt\Model\AmICitedPromptSuggestionRecordRequest**](../Model/AmICitedPromptSuggestionRecordRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedPromptSuggestionResponse**](../Model/AmICitedPromptSuggestionResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
