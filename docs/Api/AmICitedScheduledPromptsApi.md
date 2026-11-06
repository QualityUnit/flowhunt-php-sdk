# FlowHunt\AmICitedScheduledPromptsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createScheduledPrompt()**](AmICitedScheduledPromptsApi.md#createScheduledPrompt) | **POST** /v2/amicited/scheduled-prompts | Create Scheduled Prompt |
| [**deleteScheduledPrompt()**](AmICitedScheduledPromptsApi.md#deleteScheduledPrompt) | **DELETE** /v2/amicited/scheduled-prompts/{scheduled_prompt_id} | Delete Scheduled Prompt |
| [**getScheduledPrompt()**](AmICitedScheduledPromptsApi.md#getScheduledPrompt) | **GET** /v2/amicited/scheduled-prompts/{scheduled_prompt_id} | Get Scheduled Prompt |
| [**getScheduledPromptCalendar()**](AmICitedScheduledPromptsApi.md#getScheduledPromptCalendar) | **GET** /v2/amicited/scheduled-prompts/calendar | Get Scheduled Prompt Calendar |
| [**listScheduledPromptRuns()**](AmICitedScheduledPromptsApi.md#listScheduledPromptRuns) | **GET** /v2/amicited/scheduled-prompts/{scheduled_prompt_id}/runs | List Scheduled Prompt Runs |
| [**listScheduledPrompts()**](AmICitedScheduledPromptsApi.md#listScheduledPrompts) | **GET** /v2/amicited/scheduled-prompts | List Scheduled Prompts |
| [**runScheduledPromptNow()**](AmICitedScheduledPromptsApi.md#runScheduledPromptNow) | **POST** /v2/amicited/scheduled-prompts/{scheduled_prompt_id}/run | Run Scheduled Prompt Now |
| [**updateScheduledPrompt()**](AmICitedScheduledPromptsApi.md#updateScheduledPrompt) | **PATCH** /v2/amicited/scheduled-prompts/{scheduled_prompt_id} | Update Scheduled Prompt |


## `createScheduledPrompt()`

```php
createScheduledPrompt($workspace_id, $scheduled_prompt_create_request): \FlowHunt\Model\ScheduledPrompt
```

Create Scheduled Prompt

Create an active scheduled prompt.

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


$apiInstance = new FlowHunt\Api\AmICitedScheduledPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$scheduled_prompt_create_request = new \FlowHunt\Model\ScheduledPromptCreateRequest(); // \FlowHunt\Model\ScheduledPromptCreateRequest

try {
    $result = $apiInstance->createScheduledPrompt($workspace_id, $scheduled_prompt_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedScheduledPromptsApi->createScheduledPrompt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **scheduled_prompt_create_request** | [**\FlowHunt\Model\ScheduledPromptCreateRequest**](../Model/ScheduledPromptCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ScheduledPrompt**](../Model/ScheduledPrompt.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteScheduledPrompt()`

```php
deleteScheduledPrompt($scheduled_prompt_id, $workspace_id)
```

Delete Scheduled Prompt

Delete a prompt while retaining its run history.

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


$apiInstance = new FlowHunt\Api\AmICitedScheduledPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$scheduled_prompt_id = 'scheduled_prompt_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $apiInstance->deleteScheduledPrompt($scheduled_prompt_id, $workspace_id);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedScheduledPromptsApi->deleteScheduledPrompt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **scheduled_prompt_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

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

## `getScheduledPrompt()`

```php
getScheduledPrompt($scheduled_prompt_id, $workspace_id): \FlowHunt\Model\ScheduledPrompt
```

Get Scheduled Prompt

Get one scheduled prompt.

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


$apiInstance = new FlowHunt\Api\AmICitedScheduledPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$scheduled_prompt_id = 'scheduled_prompt_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getScheduledPrompt($scheduled_prompt_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedScheduledPromptsApi->getScheduledPrompt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **scheduled_prompt_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\ScheduledPrompt**](../Model/ScheduledPrompt.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getScheduledPromptCalendar()`

```php
getScheduledPromptCalendar($domain_id, $start, $end, $workspace_id): \FlowHunt\Model\ScheduledPromptCalendarResponse
```

Get Scheduled Prompt Calendar

Return upcoming occurrences and recorded runs for a date range.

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


$apiInstance = new FlowHunt\Api\AmICitedScheduledPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$start = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getScheduledPromptCalendar($domain_id, $start, $end, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedScheduledPromptsApi->getScheduledPromptCalendar: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **start** | **\DateTime**|  | |
| **end** | **\DateTime**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\ScheduledPromptCalendarResponse**](../Model/ScheduledPromptCalendarResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listScheduledPromptRuns()`

```php
listScheduledPromptRuns($scheduled_prompt_id, $workspace_id, $page, $page_size): \FlowHunt\Model\ScheduledPromptRunListResponse
```

List Scheduled Prompt Runs

List one scheduled prompt's runs, newest first.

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


$apiInstance = new FlowHunt\Api\AmICitedScheduledPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$scheduled_prompt_id = 'scheduled_prompt_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$page = 1; // int
$page_size = 20; // int

try {
    $result = $apiInstance->listScheduledPromptRuns($scheduled_prompt_id, $workspace_id, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedScheduledPromptsApi->listScheduledPromptRuns: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **scheduled_prompt_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **page** | **int**|  | [optional] [default to 1] |
| **page_size** | **int**|  | [optional] [default to 20] |

### Return type

[**\FlowHunt\Model\ScheduledPromptRunListResponse**](../Model/ScheduledPromptRunListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listScheduledPrompts()`

```php
listScheduledPrompts($domain_id, $workspace_id): \FlowHunt\Model\ScheduledPromptListResponse
```

List Scheduled Prompts

List scheduled prompts for one AmICited domain.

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


$apiInstance = new FlowHunt\Api\AmICitedScheduledPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->listScheduledPrompts($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedScheduledPromptsApi->listScheduledPrompts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\ScheduledPromptListResponse**](../Model/ScheduledPromptListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `runScheduledPromptNow()`

```php
runScheduledPromptNow($scheduled_prompt_id, $workspace_id): \FlowHunt\Model\ScheduledPromptRun
```

Run Scheduled Prompt Now

Queue an immediate run of an active scheduled prompt.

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


$apiInstance = new FlowHunt\Api\AmICitedScheduledPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$scheduled_prompt_id = 'scheduled_prompt_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->runScheduledPromptNow($scheduled_prompt_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedScheduledPromptsApi->runScheduledPromptNow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **scheduled_prompt_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\ScheduledPromptRun**](../Model/ScheduledPromptRun.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateScheduledPrompt()`

```php
updateScheduledPrompt($scheduled_prompt_id, $workspace_id, $scheduled_prompt_update_request): \FlowHunt\Model\ScheduledPrompt
```

Update Scheduled Prompt

Edit, pause, or resume a scheduled prompt.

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


$apiInstance = new FlowHunt\Api\AmICitedScheduledPromptsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$scheduled_prompt_id = 'scheduled_prompt_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$scheduled_prompt_update_request = new \FlowHunt\Model\ScheduledPromptUpdateRequest(); // \FlowHunt\Model\ScheduledPromptUpdateRequest

try {
    $result = $apiInstance->updateScheduledPrompt($scheduled_prompt_id, $workspace_id, $scheduled_prompt_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedScheduledPromptsApi->updateScheduledPrompt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **scheduled_prompt_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **scheduled_prompt_update_request** | [**\FlowHunt\Model\ScheduledPromptUpdateRequest**](../Model/ScheduledPromptUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ScheduledPrompt**](../Model/ScheduledPrompt.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
