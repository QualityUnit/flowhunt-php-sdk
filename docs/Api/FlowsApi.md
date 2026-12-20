# FlowHunt\FlowsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**bulkDeleteFlows()**](FlowsApi.md#bulkDeleteFlows) | **POST** /v2/flows/delete | Bulk Delete Flows |
| [**bulkUpdateFlows()**](FlowsApi.md#bulkUpdateFlows) | **POST** /v2/flows/update | Bulk Update Flows |
| [**cancelFlowSessionV3()**](FlowsApi.md#cancelFlowSessionV3) | **POST** /v3/flows/sessions/cancel | Cancel Flow Session V3 |
| [**createChatbotSessionV3()**](FlowsApi.md#createChatbotSessionV3) | **POST** /v3/flows/sessions/create | Create Chatbot Session V3 |
| [**createFlow()**](FlowsApi.md#createFlow) | **POST** /v2/flows/create | Create Flow |
| [**createFlowCategory()**](FlowsApi.md#createFlowCategory) | **POST** /v2/flows/categories/create | Create Flow Category |
| [**createFlowCron()**](FlowsApi.md#createFlowCron) | **POST** /v2/flows/crons/create | Create Flow Cron |
| [**createFlowSessionV3()**](FlowsApi.md#createFlowSessionV3) | **POST** /v3/flows/sessions/from_flow/create | Create Flow Session V3 |
| [**createMessageFeedbackV3()**](FlowsApi.md#createMessageFeedbackV3) | **POST** /v3/flows/sessions/feedback | Create Message Feedback V3 |
| [**deleteAttachmentV3()**](FlowsApi.md#deleteAttachmentV3) | **DELETE** /v3/flows/sessions/attachments/{file_id} | Delete Attachment V3 |
| [**deleteFlow()**](FlowsApi.md#deleteFlow) | **DELETE** /v2/flows/{flow_id} | Delete Flow |
| [**deleteFlowCategory()**](FlowsApi.md#deleteFlowCategory) | **DELETE** /v2/flows/categories/{cat_id} | Delete Flow Category |
| [**deleteFlowCron()**](FlowsApi.md#deleteFlowCron) | **DELETE** /v2/flows/crons/{flow_id}/{cron_id} | Delete Flow Cron |
| [**downloadAttachment()**](FlowsApi.md#downloadAttachment) | **GET** /v2/flows/sessions/{session_id}/attachments/{file_id} | Download attachment |
| [**executeFlowCron()**](FlowsApi.md#executeFlowCron) | **POST** /v2/flows/crons/{flow_id}/{cron_id}/execute | Execute Flow Cron |
| [**fireChatHookV3()**](FlowsApi.md#fireChatHookV3) | **POST** /v3/flows/sessions/hook | Fire Chat Hook V3 |
| [**generateCommitMessage()**](FlowsApi.md#generateCommitMessage) | **POST** /v2/flows/{flow_id}/generate-commit-msg | Generate Commit Message |
| [**get()**](FlowsApi.md#get) | **GET** /v2/flows/{flow_id} | Get |
| [**getArtefactContentV3()**](FlowsApi.md#getArtefactContentV3) | **GET** /v3/flows/sessions/artefacts/{artefact_id} | Get artefact content |
| [**getAttachmentsV3()**](FlowsApi.md#getAttachmentsV3) | **GET** /v3/flows/sessions/attachments | Get Attachments V3 |
| [**getFlowVersionPromptChanges()**](FlowsApi.md#getFlowVersionPromptChanges) | **GET** /v2/flows/{flow_id}/version_history/{version_nr}/prompt_changes | Get Flow Version Prompt Changes |
| [**getFlowVersions()**](FlowsApi.md#getFlowVersions) | **GET** /v2/flows/{flow_id}/version_history | Get Flow Versions |
| [**getInvokedFlowResults()**](FlowsApi.md#getInvokedFlowResults) | **GET** /v2/flows/{flow_id}/{task_id} | Get Invoked Flow Results |
| [**getPublicFlow()**](FlowsApi.md#getPublicFlow) | **GET** /v2/flows/public/{flow_id} | Get Public Flow |
| [**getTriggerTypes()**](FlowsApi.md#getTriggerTypes) | **POST** /v2/flows/{flow_id}/triggers | Get Trigger Types |
| [**goBackV3()**](FlowsApi.md#goBackV3) | **POST** /v3/flows/sessions/back | Go Back V3 |
| [**invokeFlow()**](FlowsApi.md#invokeFlow) | **POST** /v2/flows/{flow_id}/invoke | Invoke Flow |
| [**invokeFlowResponseV3()**](FlowsApi.md#invokeFlowResponseV3) | **POST** /v3/flows/sessions/invoke | Invoke Flow Response V3 |
| [**invokeFlowSingleton()**](FlowsApi.md#invokeFlowSingleton) | **POST** /v2/flows/{flow_id}/invoke_singleton | Invoke Flow Singleton |
| [**invokeFlowSync()**](FlowsApi.md#invokeFlowSync) | **POST** /v2/flows/{flow_id}/invoke_sync | Invoke Flow Sync |
| [**invokeSearchV3()**](FlowsApi.md#invokeSearchV3) | **POST** /v3/flows/sessions/search | Invoke Search V3 |
| [**pollFlowResponseV3()**](FlowsApi.md#pollFlowResponseV3) | **POST** /v3/flows/sessions/invocation_response/{from_timestamp} | Poll Flow Response V3 |
| [**publishFlow()**](FlowsApi.md#publishFlow) | **POST** /v2/flows/{flow_id}/publish | Publish Flow |
| [**restoreFlowVersion()**](FlowsApi.md#restoreFlowVersion) | **POST** /v2/flows/{flow_id}/version_history/{branch}/restore | Restore Flow Version |
| [**resumeHookV3()**](FlowsApi.md#resumeHookV3) | **POST** /v3/flows/sessions/resume-hook | Resume Hook V3 |
| [**search()**](FlowsApi.md#search) | **POST** /v2/flows/ | Search |
| [**searchAll()**](FlowsApi.md#searchAll) | **POST** /v2/flows/all | Search All |
| [**searchFlowCategories()**](FlowsApi.md#searchFlowCategories) | **POST** /v2/flows/categories/search | Search Flow Categories |
| [**searchFlowCrons()**](FlowsApi.md#searchFlowCrons) | **POST** /v2/flows/crons/search | Search Flow Crons |
| [**updateFlow()**](FlowsApi.md#updateFlow) | **PUT** /v2/flows/{flow_id} | Update Flow |
| [**updateFlowCategory()**](FlowsApi.md#updateFlowCategory) | **PUT** /v2/flows/categories/{cat_id} | Update Flow Category |
| [**updateFlowCron()**](FlowsApi.md#updateFlowCron) | **PUT** /v2/flows/crons/{flow_id}/{cron_id} | Update Flow Cron |
| [**updateSessionVariablesV3()**](FlowsApi.md#updateSessionVariablesV3) | **PATCH** /v3/flows/sessions/variables | Update Session Variables V3 |
| [**uploadAttachmentsV3()**](FlowsApi.md#uploadAttachmentsV3) | **POST** /v3/flows/sessions/attachments | Upload Attachments V3 |


## `bulkDeleteFlows()`

```php
bulkDeleteFlows($workspace_id, $flow_bulk_delete_request): \FlowHunt\Model\Completed
```

Bulk Delete Flows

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$flow_bulk_delete_request = new \FlowHunt\Model\FlowBulkDeleteRequest(); // \FlowHunt\Model\FlowBulkDeleteRequest

try {
    $result = $apiInstance->bulkDeleteFlows($workspace_id, $flow_bulk_delete_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->bulkDeleteFlows: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **flow_bulk_delete_request** | [**\FlowHunt\Model\FlowBulkDeleteRequest**](../Model/FlowBulkDeleteRequest.md)|  | |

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

## `bulkUpdateFlows()`

```php
bulkUpdateFlows($workspace_id, $flow_bulk_update_request): \FlowHunt\Model\Completed
```

Bulk Update Flows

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$flow_bulk_update_request = new \FlowHunt\Model\FlowBulkUpdateRequest(); // \FlowHunt\Model\FlowBulkUpdateRequest

try {
    $result = $apiInstance->bulkUpdateFlows($workspace_id, $flow_bulk_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->bulkUpdateFlows: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **flow_bulk_update_request** | [**\FlowHunt\Model\FlowBulkUpdateRequest**](../Model/FlowBulkUpdateRequest.md)|  | |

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

## `cancelFlowSessionV3()`

```php
cancelFlowSessionV3($x_fh_session_id): \FlowHunt\Model\Completed
```

Cancel Flow Session V3

Cancel the in-flight flow session resolved from the session-id header.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$x_fh_session_id = 'x_fh_session_id_example'; // string

try {
    $result = $apiInstance->cancelFlowSessionV3($x_fh_session_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->cancelFlowSessionV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **x_fh_session_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\Completed**](../Model/Completed.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createChatbotSessionV3()`

```php
createChatbotSessionV3($workspace_id, $flow_session_create_request): \FlowHunt\Model\FlowSessionResponse
```

Create Chatbot Session V3

Create an anonymous chatbot session.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$workspace_id = 'workspace_id_example'; // string
$flow_session_create_request = new \FlowHunt\Model\FlowSessionCreateRequest(); // \FlowHunt\Model\FlowSessionCreateRequest

try {
    $result = $apiInstance->createChatbotSessionV3($workspace_id, $flow_session_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->createChatbotSessionV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **flow_session_create_request** | [**\FlowHunt\Model\FlowSessionCreateRequest**](../Model/FlowSessionCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowSessionResponse**](../Model/FlowSessionResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createFlow()`

```php
createFlow($workspace_id, $flow_create): \FlowHunt\Model\FlowDetailResponse
```

Create Flow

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$flow_create = new \FlowHunt\Model\FlowCreate(); // \FlowHunt\Model\FlowCreate

try {
    $result = $apiInstance->createFlow($workspace_id, $flow_create);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->createFlow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **flow_create** | [**\FlowHunt\Model\FlowCreate**](../Model/FlowCreate.md)|  | |

### Return type

[**\FlowHunt\Model\FlowDetailResponse**](../Model/FlowDetailResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createFlowCategory()`

```php
createFlowCategory($workspace_id, $flow_category_create_request): \FlowHunt\Model\FlowCategoryResponse
```

Create Flow Category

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$flow_category_create_request = new \FlowHunt\Model\FlowCategoryCreateRequest(); // \FlowHunt\Model\FlowCategoryCreateRequest

try {
    $result = $apiInstance->createFlowCategory($workspace_id, $flow_category_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->createFlowCategory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **flow_category_create_request** | [**\FlowHunt\Model\FlowCategoryCreateRequest**](../Model/FlowCategoryCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowCategoryResponse**](../Model/FlowCategoryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createFlowCron()`

```php
createFlowCron($workspace_id, $flow_cron_create_request): \FlowHunt\Model\FlowCronResponse
```

Create Flow Cron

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$flow_cron_create_request = new \FlowHunt\Model\FlowCronCreateRequest(); // \FlowHunt\Model\FlowCronCreateRequest

try {
    $result = $apiInstance->createFlowCron($workspace_id, $flow_cron_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->createFlowCron: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **flow_cron_create_request** | [**\FlowHunt\Model\FlowCronCreateRequest**](../Model/FlowCronCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowCronResponse**](../Model/FlowCronResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createFlowSessionV3()`

```php
createFlowSessionV3($workspace_id, $flow_session_create_from_flow_request): \FlowHunt\Model\FlowSessionResponse
```

Create Flow Session V3

Create an authenticated flow session, scoped to the caller's workspace.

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$flow_session_create_from_flow_request = new \FlowHunt\Model\FlowSessionCreateFromFlowRequest(); // \FlowHunt\Model\FlowSessionCreateFromFlowRequest

try {
    $result = $apiInstance->createFlowSessionV3($workspace_id, $flow_session_create_from_flow_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->createFlowSessionV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **flow_session_create_from_flow_request** | [**\FlowHunt\Model\FlowSessionCreateFromFlowRequest**](../Model/FlowSessionCreateFromFlowRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowSessionResponse**](../Model/FlowSessionResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createMessageFeedbackV3()`

```php
createMessageFeedbackV3($x_fh_session_id, $flow_message_feedback_request): \FlowHunt\Model\FlowMessageFeedbackResponse
```

Create Message Feedback V3

Record thumbs-up/down feedback for a session message.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$x_fh_session_id = 'x_fh_session_id_example'; // string
$flow_message_feedback_request = new \FlowHunt\Model\FlowMessageFeedbackRequest(); // \FlowHunt\Model\FlowMessageFeedbackRequest

try {
    $result = $apiInstance->createMessageFeedbackV3($x_fh_session_id, $flow_message_feedback_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->createMessageFeedbackV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **x_fh_session_id** | **string**|  | |
| **flow_message_feedback_request** | [**\FlowHunt\Model\FlowMessageFeedbackRequest**](../Model/FlowMessageFeedbackRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowMessageFeedbackResponse**](../Model/FlowMessageFeedbackResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteAttachmentV3()`

```php
deleteAttachmentV3($file_id, $x_fh_session_id): \FlowHunt\Model\Completed
```

Delete Attachment V3

Delete an attachment from the session.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$file_id = 'file_id_example'; // string
$x_fh_session_id = 'x_fh_session_id_example'; // string

try {
    $result = $apiInstance->deleteAttachmentV3($file_id, $x_fh_session_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->deleteAttachmentV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **file_id** | **string**|  | |
| **x_fh_session_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\Completed**](../Model/Completed.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteFlow()`

```php
deleteFlow($flow_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Flow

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$flow_id = 'flow_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->deleteFlow($flow_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->deleteFlow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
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

## `deleteFlowCategory()`

```php
deleteFlowCategory($cat_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Flow Category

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$cat_id = 'cat_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->deleteFlowCategory($cat_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->deleteFlowCategory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **cat_id** | **string**|  | |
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

## `deleteFlowCron()`

```php
deleteFlowCron($flow_id, $cron_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Flow Cron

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$flow_id = 'flow_id_example'; // string
$cron_id = 'cron_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->deleteFlowCron($flow_id, $cron_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->deleteFlowCron: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
| **cron_id** | **string**|  | |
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

## `downloadAttachment()`

```php
downloadAttachment($session_id, $file_id): mixed
```

Download attachment

Download a specific attachment file from the session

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$session_id = 'session_id_example'; // string
$file_id = 'file_id_example'; // string

try {
    $result = $apiInstance->downloadAttachment($session_id, $file_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->downloadAttachment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **session_id** | **string**|  | |
| **file_id** | **string**|  | |

### Return type

**mixed**

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `executeFlowCron()`

```php
executeFlowCron($cron_id, $flow_id, $workspace_id): \FlowHunt\Model\TaskResponse
```

Execute Flow Cron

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$cron_id = 'cron_id_example'; // string
$flow_id = 'flow_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->executeFlowCron($cron_id, $flow_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->executeFlowCron: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **cron_id** | **string**|  | |
| **flow_id** | **string**|  | |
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

## `fireChatHookV3()`

```php
fireChatHookV3($x_fh_session_id, $flow_session_hook_request): \FlowHunt\Model\FlowSessionInvocationResponse
```

Fire Chat Hook V3

Fire a chat hook for the session (rate-limited per session).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$x_fh_session_id = 'x_fh_session_id_example'; // string
$flow_session_hook_request = new \FlowHunt\Model\FlowSessionHookRequest(); // \FlowHunt\Model\FlowSessionHookRequest

try {
    $result = $apiInstance->fireChatHookV3($x_fh_session_id, $flow_session_hook_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->fireChatHookV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **x_fh_session_id** | **string**|  | |
| **flow_session_hook_request** | [**\FlowHunt\Model\FlowSessionHookRequest**](../Model/FlowSessionHookRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowSessionInvocationResponse**](../Model/FlowSessionInvocationResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `generateCommitMessage()`

```php
generateCommitMessage($flow_id, $workspace_id): \FlowHunt\Model\FlowCommitResponse
```

Generate Commit Message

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$flow_id = 'flow_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->generateCommitMessage($flow_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->generateCommitMessage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\FlowCommitResponse**](../Model/FlowCommitResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `get()`

```php
get($flow_id, $workspace_id, $branch): \FlowHunt\Model\FlowDetailResponse
```

Get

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$flow_id = 'flow_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$branch = 'D'; // string

try {
    $result = $apiInstance->get($flow_id, $workspace_id, $branch);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->get: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **branch** | **string**|  | [optional] [default to &#39;D&#39;] |

### Return type

[**\FlowHunt\Model\FlowDetailResponse**](../Model/FlowDetailResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getArtefactContentV3()`

```php
getArtefactContentV3($artefact_id, $x_fh_session_id): \FlowHunt\Model\FlowSessionArtefactContentResponse
```

Get artefact content

Retrieve the content of a specific artefact file created by Deep Agent

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$artefact_id = 'artefact_id_example'; // string
$x_fh_session_id = 'x_fh_session_id_example'; // string

try {
    $result = $apiInstance->getArtefactContentV3($artefact_id, $x_fh_session_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->getArtefactContentV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **artefact_id** | **string**|  | |
| **x_fh_session_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\FlowSessionArtefactContentResponse**](../Model/FlowSessionArtefactContentResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAttachmentsV3()`

```php
getAttachmentsV3($x_fh_session_id): \FlowHunt\Model\InhouseAttachment[]
```

Get Attachments V3

List attachments uploaded to the session.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$x_fh_session_id = 'x_fh_session_id_example'; // string

try {
    $result = $apiInstance->getAttachmentsV3($x_fh_session_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->getAttachmentsV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **x_fh_session_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\InhouseAttachment[]**](../Model/InhouseAttachment.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getFlowVersionPromptChanges()`

```php
getFlowVersionPromptChanges($flow_id, $version_nr, $workspace_id): \FlowHunt\Model\FlowVersionPromptChangesResponse
```

Get Flow Version Prompt Changes

Return the agent system prompts that changed in a flow version.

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$flow_id = 'flow_id_example'; // string
$version_nr = 56; // int
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getFlowVersionPromptChanges($flow_id, $version_nr, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->getFlowVersionPromptChanges: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
| **version_nr** | **int**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\FlowVersionPromptChangesResponse**](../Model/FlowVersionPromptChangesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getFlowVersions()`

```php
getFlowVersions($flow_id, $workspace_id): \FlowHunt\Model\FlowVersionHistoryResponse[]
```

Get Flow Versions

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$flow_id = 'flow_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getFlowVersions($flow_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->getFlowVersions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\FlowVersionHistoryResponse[]**](../Model/FlowVersionHistoryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getInvokedFlowResults()`

```php
getInvokedFlowResults($flow_id, $task_id, $workspace_id): \FlowHunt\Model\TaskResponse
```

Get Invoked Flow Results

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$flow_id = 'flow_id_example'; // string
$task_id = 'task_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getInvokedFlowResults($flow_id, $task_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->getInvokedFlowResults: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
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

## `getPublicFlow()`

```php
getPublicFlow($flow_id): \FlowHunt\Model\FlowDetailResponse
```

Get Public Flow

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$flow_id = 'flow_id_example'; // string

try {
    $result = $apiInstance->getPublicFlow($flow_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->getPublicFlow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\FlowDetailResponse**](../Model/FlowDetailResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getTriggerTypes()`

```php
getTriggerTypes($flow_id, $workspace_id): \FlowHunt\Model\TriggerResponse
```

Get Trigger Types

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$flow_id = 'flow_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getTriggerTypes($flow_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->getTriggerTypes: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\TriggerResponse**](../Model/TriggerResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `goBackV3()`

```php
goBackV3($x_fh_session_id, $flow_session_back_request): \FlowHunt\Model\Completed
```

Go Back V3

Return the chat to the Conversation Anchor before the current one.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$x_fh_session_id = 'x_fh_session_id_example'; // string
$flow_session_back_request = new \FlowHunt\Model\FlowSessionBackRequest(); // \FlowHunt\Model\FlowSessionBackRequest

try {
    $result = $apiInstance->goBackV3($x_fh_session_id, $flow_session_back_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->goBackV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **x_fh_session_id** | **string**|  | |
| **flow_session_back_request** | [**\FlowHunt\Model\FlowSessionBackRequest**](../Model/FlowSessionBackRequest.md)|  | [optional] |

### Return type

[**\FlowHunt\Model\Completed**](../Model/Completed.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `invokeFlow()`

```php
invokeFlow($flow_id, $workspace_id, $flow_invoke_request): \FlowHunt\Model\TaskResponse
```

Invoke Flow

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$flow_id = 'flow_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$flow_invoke_request = new \FlowHunt\Model\FlowInvokeRequest(); // \FlowHunt\Model\FlowInvokeRequest

try {
    $result = $apiInstance->invokeFlow($flow_id, $workspace_id, $flow_invoke_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->invokeFlow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **flow_invoke_request** | [**\FlowHunt\Model\FlowInvokeRequest**](../Model/FlowInvokeRequest.md)|  | |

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

## `invokeFlowResponseV3()`

```php
invokeFlowResponseV3($x_fh_session_id, $flow_session_invoke_request): \FlowHunt\Model\FlowSessionInvocationResponse
```

Invoke Flow Response V3

Invoke the flow with a new user message and return the invocation task.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$x_fh_session_id = 'x_fh_session_id_example'; // string
$flow_session_invoke_request = new \FlowHunt\Model\FlowSessionInvokeRequest(); // \FlowHunt\Model\FlowSessionInvokeRequest

try {
    $result = $apiInstance->invokeFlowResponseV3($x_fh_session_id, $flow_session_invoke_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->invokeFlowResponseV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **x_fh_session_id** | **string**|  | |
| **flow_session_invoke_request** | [**\FlowHunt\Model\FlowSessionInvokeRequest**](../Model/FlowSessionInvokeRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowSessionInvocationResponse**](../Model/FlowSessionInvocationResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `invokeFlowSingleton()`

```php
invokeFlowSingleton($flow_id, $workspace_id, $flow_invoke_request): \FlowHunt\Model\TaskResponse
```

Invoke Flow Singleton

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$flow_id = 'flow_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$flow_invoke_request = new \FlowHunt\Model\FlowInvokeRequest(); // \FlowHunt\Model\FlowInvokeRequest

try {
    $result = $apiInstance->invokeFlowSingleton($flow_id, $workspace_id, $flow_invoke_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->invokeFlowSingleton: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **flow_invoke_request** | [**\FlowHunt\Model\FlowInvokeRequest**](../Model/FlowInvokeRequest.md)|  | |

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

## `invokeFlowSync()`

```php
invokeFlowSync($flow_id, $workspace_id, $flow_invoke_sync_request): \FlowHunt\Model\FlowInvokeResponse
```

Invoke Flow Sync

Run the published flow and return its answer in the same response.  Waits up to `timeout_seconds` (1 to 120). A run that fails returns 200 with status ERROR; a run that does not finish in time is cancelled and returns 504.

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$flow_id = 'flow_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$flow_invoke_sync_request = new \FlowHunt\Model\FlowInvokeSyncRequest(); // \FlowHunt\Model\FlowInvokeSyncRequest

try {
    $result = $apiInstance->invokeFlowSync($flow_id, $workspace_id, $flow_invoke_sync_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->invokeFlowSync: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **flow_invoke_sync_request** | [**\FlowHunt\Model\FlowInvokeSyncRequest**](../Model/FlowInvokeSyncRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowInvokeResponse**](../Model/FlowInvokeResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `invokeSearchV3()`

```php
invokeSearchV3($x_fh_session_id, $flow_session_search_request): \FlowHunt\Model\FlowSessionInvocationResponse
```

Invoke Search V3

Run the flow from its Search On Type trigger with the typed phrase.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$x_fh_session_id = 'x_fh_session_id_example'; // string
$flow_session_search_request = new \FlowHunt\Model\FlowSessionSearchRequest(); // \FlowHunt\Model\FlowSessionSearchRequest

try {
    $result = $apiInstance->invokeSearchV3($x_fh_session_id, $flow_session_search_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->invokeSearchV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **x_fh_session_id** | **string**|  | |
| **flow_session_search_request** | [**\FlowHunt\Model\FlowSessionSearchRequest**](../Model/FlowSessionSearchRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowSessionInvocationResponse**](../Model/FlowSessionInvocationResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `pollFlowResponseV3()`

```php
pollFlowResponseV3($from_timestamp, $x_fh_session_id): \FlowHunt\Model\FlowSessionEvent[]
```

Poll Flow Response V3

Poll for flow invocation events produced since ``from_timestamp``.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$from_timestamp = 56; // int
$x_fh_session_id = 'x_fh_session_id_example'; // string

try {
    $result = $apiInstance->pollFlowResponseV3($from_timestamp, $x_fh_session_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->pollFlowResponseV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **from_timestamp** | **int**|  | |
| **x_fh_session_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\FlowSessionEvent[]**](../Model/FlowSessionEvent.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `publishFlow()`

```php
publishFlow($flow_id, $workspace_id, $flow_commit_request): \FlowHunt\Model\FlowDetailResponse
```

Publish Flow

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$flow_id = 'flow_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$flow_commit_request = new \FlowHunt\Model\FlowCommitRequest(); // \FlowHunt\Model\FlowCommitRequest

try {
    $result = $apiInstance->publishFlow($flow_id, $workspace_id, $flow_commit_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->publishFlow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **flow_commit_request** | [**\FlowHunt\Model\FlowCommitRequest**](../Model/FlowCommitRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowDetailResponse**](../Model/FlowDetailResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `restoreFlowVersion()`

```php
restoreFlowVersion($flow_id, $branch, $workspace_id): \FlowHunt\Model\Completed
```

Restore Flow Version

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$flow_id = 'flow_id_example'; // string
$branch = 'branch_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->restoreFlowVersion($flow_id, $branch, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->restoreFlowVersion: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
| **branch** | **string**|  | |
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

## `resumeHookV3()`

```php
resumeHookV3($x_fh_session_id, $flow_session_resume_hook_request): \FlowHunt\Model\Completed
```

Resume Hook V3

Resume a paused flow session from a human-in-the-loop hook.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$x_fh_session_id = 'x_fh_session_id_example'; // string
$flow_session_resume_hook_request = new \FlowHunt\Model\FlowSessionResumeHookRequest(); // \FlowHunt\Model\FlowSessionResumeHookRequest

try {
    $result = $apiInstance->resumeHookV3($x_fh_session_id, $flow_session_resume_hook_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->resumeHookV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **x_fh_session_id** | **string**|  | |
| **flow_session_resume_hook_request** | [**\FlowHunt\Model\FlowSessionResumeHookRequest**](../Model/FlowSessionResumeHookRequest.md)|  | |

### Return type

[**\FlowHunt\Model\Completed**](../Model/Completed.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `search()`

```php
search($workspace_id, $flow_search_request): \FlowHunt\Model\FlowResponse[]
```

Search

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$flow_search_request = new \FlowHunt\Model\FlowSearchRequest(); // \FlowHunt\Model\FlowSearchRequest

try {
    $result = $apiInstance->search($workspace_id, $flow_search_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->search: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **flow_search_request** | [**\FlowHunt\Model\FlowSearchRequest**](../Model/FlowSearchRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowResponse[]**](../Model/FlowResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchAll()`

```php
searchAll($workspace_id, $all_flows_search_request): \FlowHunt\Model\FlowResponse[]
```

Search All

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$all_flows_search_request = new \FlowHunt\Model\AllFlowsSearchRequest(); // \FlowHunt\Model\AllFlowsSearchRequest

try {
    $result = $apiInstance->searchAll($workspace_id, $all_flows_search_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->searchAll: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **all_flows_search_request** | [**\FlowHunt\Model\AllFlowsSearchRequest**](../Model/AllFlowsSearchRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowResponse[]**](../Model/FlowResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchFlowCategories()`

```php
searchFlowCategories($workspace_id, $flow_category_search_request): \FlowHunt\Model\FlowCategoryResponse[]
```

Search Flow Categories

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$flow_category_search_request = new \FlowHunt\Model\FlowCategorySearchRequest(); // \FlowHunt\Model\FlowCategorySearchRequest

try {
    $result = $apiInstance->searchFlowCategories($workspace_id, $flow_category_search_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->searchFlowCategories: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **flow_category_search_request** | [**\FlowHunt\Model\FlowCategorySearchRequest**](../Model/FlowCategorySearchRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowCategoryResponse[]**](../Model/FlowCategoryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchFlowCrons()`

```php
searchFlowCrons($workspace_id, $flow_cron_search_request): \FlowHunt\Model\FlowCronResponse[]
```

Search Flow Crons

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$flow_cron_search_request = new \FlowHunt\Model\FlowCronSearchRequest(); // \FlowHunt\Model\FlowCronSearchRequest

try {
    $result = $apiInstance->searchFlowCrons($workspace_id, $flow_cron_search_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->searchFlowCrons: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **flow_cron_search_request** | [**\FlowHunt\Model\FlowCronSearchRequest**](../Model/FlowCronSearchRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowCronResponse[]**](../Model/FlowCronResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateFlow()`

```php
updateFlow($flow_id, $workspace_id, $flow_update): \FlowHunt\Model\FlowDetailResponse
```

Update Flow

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$flow_id = 'flow_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$flow_update = new \FlowHunt\Model\FlowUpdate(); // \FlowHunt\Model\FlowUpdate

try {
    $result = $apiInstance->updateFlow($flow_id, $workspace_id, $flow_update);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->updateFlow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **flow_update** | [**\FlowHunt\Model\FlowUpdate**](../Model/FlowUpdate.md)|  | |

### Return type

[**\FlowHunt\Model\FlowDetailResponse**](../Model/FlowDetailResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateFlowCategory()`

```php
updateFlowCategory($cat_id, $workspace_id, $flow_category_create_request): \FlowHunt\Model\FlowCategoryResponse
```

Update Flow Category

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$cat_id = 'cat_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$flow_category_create_request = new \FlowHunt\Model\FlowCategoryCreateRequest(); // \FlowHunt\Model\FlowCategoryCreateRequest

try {
    $result = $apiInstance->updateFlowCategory($cat_id, $workspace_id, $flow_category_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->updateFlowCategory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **cat_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **flow_category_create_request** | [**\FlowHunt\Model\FlowCategoryCreateRequest**](../Model/FlowCategoryCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowCategoryResponse**](../Model/FlowCategoryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateFlowCron()`

```php
updateFlowCron($cron_id, $flow_id, $workspace_id, $flow_cron_update_request): \FlowHunt\Model\FlowCronResponse
```

Update Flow Cron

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


$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$cron_id = 'cron_id_example'; // string
$flow_id = 'flow_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$flow_cron_update_request = new \FlowHunt\Model\FlowCronUpdateRequest(); // \FlowHunt\Model\FlowCronUpdateRequest

try {
    $result = $apiInstance->updateFlowCron($cron_id, $flow_id, $workspace_id, $flow_cron_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->updateFlowCron: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **cron_id** | **string**|  | |
| **flow_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **flow_cron_update_request** | [**\FlowHunt\Model\FlowCronUpdateRequest**](../Model/FlowCronUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowCronResponse**](../Model/FlowCronResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSessionVariablesV3()`

```php
updateSessionVariablesV3($x_fh_session_id, $flow_session_variables_request): \FlowHunt\Model\FlowSessionVariablesResponse
```

Update Session Variables V3

Update the session's flow variables.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$x_fh_session_id = 'x_fh_session_id_example'; // string
$flow_session_variables_request = new \FlowHunt\Model\FlowSessionVariablesRequest(); // \FlowHunt\Model\FlowSessionVariablesRequest

try {
    $result = $apiInstance->updateSessionVariablesV3($x_fh_session_id, $flow_session_variables_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->updateSessionVariablesV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **x_fh_session_id** | **string**|  | |
| **flow_session_variables_request** | [**\FlowHunt\Model\FlowSessionVariablesRequest**](../Model/FlowSessionVariablesRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowSessionVariablesResponse**](../Model/FlowSessionVariablesResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `uploadAttachmentsV3()`

```php
uploadAttachmentsV3($x_fh_session_id, $file): \FlowHunt\Model\InhouseAttachment
```

Upload Attachments V3

Upload an attachment to the session.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$x_fh_session_id = 'x_fh_session_id_example'; // string
$file = '/path/to/file.txt'; // \SplFileObject

try {
    $result = $apiInstance->uploadAttachmentsV3($x_fh_session_id, $file);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowsApi->uploadAttachmentsV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **x_fh_session_id** | **string**|  | |
| **file** | **\SplFileObject****\SplFileObject**|  | |

### Return type

[**\FlowHunt\Model\InhouseAttachment**](../Model/InhouseAttachment.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
