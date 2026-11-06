# FlowHunt\FlowSessionsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**applyImprovedPrompt()**](FlowSessionsApi.md#applyImprovedPrompt) | **POST** /v2/chatbots/sessions/{session_id}/improve_prompt/apply | Apply Improved Prompt |
| [**deleteChatbotSessionView()**](FlowSessionsApi.md#deleteChatbotSessionView) | **DELETE** /v2/chatbots/sessions/{session_id} | Delete Chatbot Session View |
| [**getChartFeedback()**](FlowSessionsApi.md#getChartFeedback) | **POST** /v2/chatbots/sessions/charts | Get Chart Feedback |
| [**getChartSessionDuration()**](FlowSessionsApi.md#getChartSessionDuration) | **POST** /v2/chatbots/sessions/chart_session_duration | Get Chart Session Duration |
| [**getChatbotSessionView()**](FlowSessionsApi.md#getChatbotSessionView) | **GET** /v2/chatbots/sessions/{session_id} | Get Chatbot Session View |
| [**getChatbotSessionsCsvExportStatus()**](FlowSessionsApi.md#getChatbotSessionsCsvExportStatus) | **GET** /v2/chatbots/sessions/search/export-csv/{task_id} | Get Chatbot Sessions Csv Export Status |
| [**getToolCallsChartFeedback()**](FlowSessionsApi.md#getToolCallsChartFeedback) | **POST** /v2/chatbots/sessions/chart_tool_calls | Get Tool Calls Chart Feedback |
| [**improvePromptFromHistory()**](FlowSessionsApi.md#improvePromptFromHistory) | **POST** /v2/chatbots/sessions/{session_id}/improve_prompt | Improve Prompt From History |
| [**pollImprovedPrompt()**](FlowSessionsApi.md#pollImprovedPrompt) | **POST** /v2/chatbots/sessions/{session_id}/improve_prompt/status | Poll Improved Prompt |
| [**searchChatbotSessionsView()**](FlowSessionsApi.md#searchChatbotSessionsView) | **POST** /v2/chatbots/sessions/search | Search Chatbot Sessions View |
| [**searchFlowEvent()**](FlowSessionsApi.md#searchFlowEvent) | **POST** /v2/chatbots/sessions/search_event | Search Flow Event |
| [**startChatbotSessionsCsvExport()**](FlowSessionsApi.md#startChatbotSessionsCsvExport) | **POST** /v2/chatbots/sessions/search/export-csv | Start Chatbot Sessions Csv Export |
| [**updateChatbotSessionView()**](FlowSessionsApi.md#updateChatbotSessionView) | **PUT** /v2/chatbots/sessions/{session_id} | Update Chatbot Session View |


## `applyImprovedPrompt()`

```php
applyImprovedPrompt($session_id, $workspace_id, $apply_improved_prompt_request): \FlowHunt\Model\Completed
```

Apply Improved Prompt

Write a reviewed system prompt and publish the AI Studio flow.  For an AI Studio agent this updates the selected prompt in the saved draft, then publishes that whole draft before returning success. Agent-team projects have no draft/publish concept, so an AI Projects agent is refused (400) rather than written live.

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


$apiInstance = new FlowHunt\Api\FlowSessionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$session_id = 'session_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$apply_improved_prompt_request = new \FlowHunt\Model\ApplyImprovedPromptRequest(); // \FlowHunt\Model\ApplyImprovedPromptRequest

try {
    $result = $apiInstance->applyImprovedPrompt($session_id, $workspace_id, $apply_improved_prompt_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowSessionsApi->applyImprovedPrompt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **session_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **apply_improved_prompt_request** | [**\FlowHunt\Model\ApplyImprovedPromptRequest**](../Model/ApplyImprovedPromptRequest.md)|  | |

### Return type

[**\FlowHunt\Model\Completed**](../Model/Completed.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteChatbotSessionView()`

```php
deleteChatbotSessionView($session_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Chatbot Session View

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


$apiInstance = new FlowHunt\Api\FlowSessionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$session_id = 'session_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->deleteChatbotSessionView($session_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowSessionsApi->deleteChatbotSessionView: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **session_id** | **string**|  | |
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

## `getChartFeedback()`

```php
getChartFeedback($workspace_id, $session_charts_request): \FlowHunt\Model\FeedbackChartResponse
```

Get Chart Feedback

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


$apiInstance = new FlowHunt\Api\FlowSessionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$session_charts_request = new \FlowHunt\Model\SessionChartsRequest(); // \FlowHunt\Model\SessionChartsRequest

try {
    $result = $apiInstance->getChartFeedback($workspace_id, $session_charts_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowSessionsApi->getChartFeedback: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **session_charts_request** | [**\FlowHunt\Model\SessionChartsRequest**](../Model/SessionChartsRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FeedbackChartResponse**](../Model/FeedbackChartResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getChartSessionDuration()`

```php
getChartSessionDuration($workspace_id, $session_charts_request): \FlowHunt\Model\ChartSessionDurationResponse
```

Get Chart Session Duration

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


$apiInstance = new FlowHunt\Api\FlowSessionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$session_charts_request = new \FlowHunt\Model\SessionChartsRequest(); // \FlowHunt\Model\SessionChartsRequest

try {
    $result = $apiInstance->getChartSessionDuration($workspace_id, $session_charts_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowSessionsApi->getChartSessionDuration: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **session_charts_request** | [**\FlowHunt\Model\SessionChartsRequest**](../Model/SessionChartsRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ChartSessionDurationResponse**](../Model/ChartSessionDurationResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getChatbotSessionView()`

```php
getChatbotSessionView($session_id, $workspace_id): \FlowHunt\Model\FlowSessionViewResponse
```

Get Chatbot Session View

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


$apiInstance = new FlowHunt\Api\FlowSessionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$session_id = 'session_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getChatbotSessionView($session_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowSessionsApi->getChatbotSessionView: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **session_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\FlowSessionViewResponse**](../Model/FlowSessionViewResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getChatbotSessionsCsvExportStatus()`

```php
getChatbotSessionsCsvExportStatus($task_id, $workspace_id): \FlowHunt\Model\TaskResponse
```

Get Chatbot Sessions Csv Export Status

Poll an async chatbot-history CSV export.  On SUCCESS the ``result`` field carries a presigned URL to the CSV.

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


$apiInstance = new FlowHunt\Api\FlowSessionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$task_id = 'task_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getChatbotSessionsCsvExportStatus($task_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowSessionsApi->getChatbotSessionsCsvExportStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **task_id** | **string**|  | |
| **workspace_id** | **string**|  | |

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

## `getToolCallsChartFeedback()`

```php
getToolCallsChartFeedback($workspace_id, $charts_feedback_request): \FlowHunt\Model\ToolCallFeedbackResponse[]
```

Get Tool Calls Chart Feedback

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


$apiInstance = new FlowHunt\Api\FlowSessionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$charts_feedback_request = new \FlowHunt\Model\ChartsFeedbackRequest(); // \FlowHunt\Model\ChartsFeedbackRequest

try {
    $result = $apiInstance->getToolCallsChartFeedback($workspace_id, $charts_feedback_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowSessionsApi->getToolCallsChartFeedback: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **charts_feedback_request** | [**\FlowHunt\Model\ChartsFeedbackRequest**](../Model/ChartsFeedbackRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ToolCallFeedbackResponse[]**](../Model/ToolCallFeedbackResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `improvePromptFromHistory()`

```php
improvePromptFromHistory($session_id, $workspace_id, $improve_prompt_from_history_request): \FlowHunt\Model\ImprovedPromptFromHistoryResponse
```

Improve Prompt From History

Suggest a system-prompt change for the agent that ran this session.  The transcript and the agent's current prompt are resolved server-side — the caller sends only its annotation.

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


$apiInstance = new FlowHunt\Api\FlowSessionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$session_id = 'session_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$improve_prompt_from_history_request = new \FlowHunt\Model\ImprovePromptFromHistoryRequest(); // \FlowHunt\Model\ImprovePromptFromHistoryRequest

try {
    $result = $apiInstance->improvePromptFromHistory($session_id, $workspace_id, $improve_prompt_from_history_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowSessionsApi->improvePromptFromHistory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **session_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **improve_prompt_from_history_request** | [**\FlowHunt\Model\ImprovePromptFromHistoryRequest**](../Model/ImprovePromptFromHistoryRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ImprovedPromptFromHistoryResponse**](../Model/ImprovedPromptFromHistoryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `pollImprovedPrompt()`

```php
pollImprovedPrompt($session_id, $workspace_id, $poll_improved_prompt_request): \FlowHunt\Model\ImprovedPromptFromHistoryResponse
```

Poll Improved Prompt

Poll a rewrite started by ``improve_prompt``.  Returns PENDING while the suggester flow runs, then the parsed suggestion (SUCCESS) or no suggestion (FAILED). The suggester is never waited on inside a request — this is polled on a timer instead.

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


$apiInstance = new FlowHunt\Api\FlowSessionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$session_id = 'session_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$poll_improved_prompt_request = new \FlowHunt\Model\PollImprovedPromptRequest(); // \FlowHunt\Model\PollImprovedPromptRequest

try {
    $result = $apiInstance->pollImprovedPrompt($session_id, $workspace_id, $poll_improved_prompt_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowSessionsApi->pollImprovedPrompt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **session_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **poll_improved_prompt_request** | [**\FlowHunt\Model\PollImprovedPromptRequest**](../Model/PollImprovedPromptRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ImprovedPromptFromHistoryResponse**](../Model/ImprovedPromptFromHistoryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchChatbotSessionsView()`

```php
searchChatbotSessionsView($workspace_id, $flow_session_view_search_request): \FlowHunt\Model\FlowSessionViewResponse[]
```

Search Chatbot Sessions View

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


$apiInstance = new FlowHunt\Api\FlowSessionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$flow_session_view_search_request = new \FlowHunt\Model\FlowSessionViewSearchRequest(); // \FlowHunt\Model\FlowSessionViewSearchRequest

try {
    $result = $apiInstance->searchChatbotSessionsView($workspace_id, $flow_session_view_search_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowSessionsApi->searchChatbotSessionsView: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **flow_session_view_search_request** | [**\FlowHunt\Model\FlowSessionViewSearchRequest**](../Model/FlowSessionViewSearchRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowSessionViewResponse[]**](../Model/FlowSessionViewResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchFlowEvent()`

```php
searchFlowEvent($workspace_id, $flow_events_search_request): \FlowHunt\Model\FlowEventsSearchResponse[]
```

Search Flow Event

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


$apiInstance = new FlowHunt\Api\FlowSessionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$flow_events_search_request = new \FlowHunt\Model\FlowEventsSearchRequest(); // \FlowHunt\Model\FlowEventsSearchRequest

try {
    $result = $apiInstance->searchFlowEvent($workspace_id, $flow_events_search_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowSessionsApi->searchFlowEvent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **flow_events_search_request** | [**\FlowHunt\Model\FlowEventsSearchRequest**](../Model/FlowEventsSearchRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowEventsSearchResponse[]**](../Model/FlowEventsSearchResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `startChatbotSessionsCsvExport()`

```php
startChatbotSessionsCsvExport($workspace_id, $flow_session_view_export_request): \FlowHunt\Model\TaskResponse
```

Start Chatbot Sessions Csv Export

Start an async CSV export of the current chatbot session view scope.  Returns a task id; poll ``GET /search/export-csv/{task_id}`` for the presigned download URL.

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


$apiInstance = new FlowHunt\Api\FlowSessionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$flow_session_view_export_request = new \FlowHunt\Model\FlowSessionViewExportRequest(); // \FlowHunt\Model\FlowSessionViewExportRequest

try {
    $result = $apiInstance->startChatbotSessionsCsvExport($workspace_id, $flow_session_view_export_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowSessionsApi->startChatbotSessionsCsvExport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **flow_session_view_export_request** | [**\FlowHunt\Model\FlowSessionViewExportRequest**](../Model/FlowSessionViewExportRequest.md)|  | |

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

## `updateChatbotSessionView()`

```php
updateChatbotSessionView($session_id, $workspace_id, $flow_session_view_update_request): \FlowHunt\Model\FlowSessionViewResponse
```

Update Chatbot Session View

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


$apiInstance = new FlowHunt\Api\FlowSessionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$session_id = 'session_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$flow_session_view_update_request = new \FlowHunt\Model\FlowSessionViewUpdateRequest(); // \FlowHunt\Model\FlowSessionViewUpdateRequest

try {
    $result = $apiInstance->updateChatbotSessionView($session_id, $workspace_id, $flow_session_view_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowSessionsApi->updateChatbotSessionView: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **session_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **flow_session_view_update_request** | [**\FlowHunt\Model\FlowSessionViewUpdateRequest**](../Model/FlowSessionViewUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowSessionViewResponse**](../Model/FlowSessionViewResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
