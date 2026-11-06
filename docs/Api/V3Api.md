# FlowHunt\V3Api

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**cancelFlowSessionV3()**](V3Api.md#cancelFlowSessionV3) | **POST** /v3/flows/sessions/cancel | Cancel Flow Session V3 |
| [**checkMigrationReadiness()**](V3Api.md#checkMigrationReadiness) | **GET** /v3/flows/{flow_id}/migration-readiness | Check Migration Readiness |
| [**createChatbotSessionV3()**](V3Api.md#createChatbotSessionV3) | **POST** /v3/flows/sessions/create | Create Chatbot Session V3 |
| [**createFlowSessionV3()**](V3Api.md#createFlowSessionV3) | **POST** /v3/flows/sessions/from_flow/create | Create Flow Session V3 |
| [**createMessageFeedbackV3()**](V3Api.md#createMessageFeedbackV3) | **POST** /v3/flows/sessions/feedback | Create Message Feedback V3 |
| [**createV3FlowAssistantSession()**](V3Api.md#createV3FlowAssistantSession) | **POST** /v3/flow-assistants/create | Create V3 Flow Assistant Session |
| [**deleteAttachmentV3()**](V3Api.md#deleteAttachmentV3) | **DELETE** /v3/flows/sessions/attachments/{file_id} | Delete Attachment V3 |
| [**fireChatHookV3()**](V3Api.md#fireChatHookV3) | **POST** /v3/flows/sessions/hook | Fire Chat Hook V3 |
| [**fireSessionClosed()**](V3Api.md#fireSessionClosed) | **POST** /v3/flows/{flow_id}/sessions/{session_id}/fire-session-closed | Fire Session Closed |
| [**getAllComponentsV3()**](V3Api.md#getAllComponentsV3) | **GET** /v3/flows/components/all | Get All Components V3 |
| [**getArtefactContentV3()**](V3Api.md#getArtefactContentV3) | **GET** /v3/flows/sessions/artefacts/{artefact_id} | Get artefact content |
| [**getAttachmentsV3()**](V3Api.md#getAttachmentsV3) | **GET** /v3/flows/sessions/attachments | Get Attachments V3 |
| [**getTool()**](V3Api.md#getTool) | **GET** /v3/tools/{step_name} | Get Tool |
| [**getV3Components()**](V3Api.md#getV3Components) | **GET** /v3/flows/components/v3 | Get V3 Components |
| [**goBackV3()**](V3Api.md#goBackV3) | **POST** /v3/flows/sessions/back | Go Back V3 |
| [**invokeFlowResponseV3()**](V3Api.md#invokeFlowResponseV3) | **POST** /v3/flows/sessions/invoke | Invoke Flow Response V3 |
| [**invokeSearchV3()**](V3Api.md#invokeSearchV3) | **POST** /v3/flows/sessions/search | Invoke Search V3 |
| [**invokeV3FlowAssistantResponse()**](V3Api.md#invokeV3FlowAssistantResponse) | **POST** /v3/flow-assistants/{session_id}/invoke | Invoke V3 Flow Assistant Response |
| [**listTools()**](V3Api.md#listTools) | **GET** /v3/tools | List Tools |
| [**migrateFlowToV3()**](V3Api.md#migrateFlowToV3) | **POST** /v3/flows/{flow_id}/migrate-to-v3 | Migrate Flow To V3 |
| [**pollFlowResponseV3()**](V3Api.md#pollFlowResponseV3) | **POST** /v3/flows/sessions/invocation_response/{from_timestamp} | Poll Flow Response V3 |
| [**pollUiElementAssistant()**](V3Api.md#pollUiElementAssistant) | **POST** /v3/flow-assistants/ui-element/{session_id}/events/{from_timestamp} | Poll Ui Element Assistant |
| [**pollV3FlowAssistantResponse()**](V3Api.md#pollV3FlowAssistantResponse) | **POST** /v3/flow-assistants/{session_id}/invocation_response/{from_timestamp} | Poll V3 Flow Assistant Response |
| [**resumeHookV3()**](V3Api.md#resumeHookV3) | **POST** /v3/flows/sessions/resume-hook | Resume Hook V3 |
| [**startUiElementAssistant()**](V3Api.md#startUiElementAssistant) | **POST** /v3/flow-assistants/ui-element | Start Ui Element Assistant |
| [**updateSessionVariablesV3()**](V3Api.md#updateSessionVariablesV3) | **PATCH** /v3/flows/sessions/variables | Update Session Variables V3 |
| [**uploadAttachmentsV3()**](V3Api.md#uploadAttachmentsV3) | **POST** /v3/flows/sessions/attachments | Upload Attachments V3 |
| [**validateComponent()**](V3Api.md#validateComponent) | **POST** /v3/flows/components/{component_id}/validate | Validate Component |
| [**validateFlow()**](V3Api.md#validateFlow) | **POST** /v3/flows/validate | Validate Flow |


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



$apiInstance = new FlowHunt\Api\V3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$x_fh_session_id = 'x_fh_session_id_example'; // string

try {
    $result = $apiInstance->cancelFlowSessionV3($x_fh_session_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling V3Api->cancelFlowSessionV3: ', $e->getMessage(), PHP_EOL;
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

## `checkMigrationReadiness()`

```php
checkMigrationReadiness($flow_id, $workspace_id): array<string,mixed>
```

Check Migration Readiness

Check if a flow is ready to be migrated to v3.  Returns information about: - Whether the flow can be migrated - Current engine version - Incompatible components (if any) - List of available v3 components  Args:     workspace_id: The workspace ID     flow_id: The flow ID to check     flow_v3_controller: Injected controller     user: Current authenticated user  Returns:     Dict with migration readiness information

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\V3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$flow_id = 'flow_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->checkMigrationReadiness($flow_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling V3Api->checkMigrationReadiness: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

**array<string,mixed>**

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



$apiInstance = new FlowHunt\Api\V3Api(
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
    echo 'Exception when calling V3Api->createChatbotSessionV3: ', $e->getMessage(), PHP_EOL;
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


$apiInstance = new FlowHunt\Api\V3Api(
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
    echo 'Exception when calling V3Api->createFlowSessionV3: ', $e->getMessage(), PHP_EOL;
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



$apiInstance = new FlowHunt\Api\V3Api(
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
    echo 'Exception when calling V3Api->createMessageFeedbackV3: ', $e->getMessage(), PHP_EOL;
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

## `createV3FlowAssistantSession()`

```php
createV3FlowAssistantSession($workspace_id, $flow_assistant_session_create_request): \FlowHunt\Model\FlowSessionResponse
```

Create V3 Flow Assistant Session

Create a new assistant session.  Returns session_id and created_at for the new session.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\V3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$flow_assistant_session_create_request = new \FlowHunt\Model\FlowAssistantSessionCreateRequest(); // \FlowHunt\Model\FlowAssistantSessionCreateRequest

try {
    $result = $apiInstance->createV3FlowAssistantSession($workspace_id, $flow_assistant_session_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling V3Api->createV3FlowAssistantSession: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **flow_assistant_session_create_request** | [**\FlowHunt\Model\FlowAssistantSessionCreateRequest**](../Model/FlowAssistantSessionCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowSessionResponse**](../Model/FlowSessionResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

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



$apiInstance = new FlowHunt\Api\V3Api(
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
    echo 'Exception when calling V3Api->deleteAttachmentV3: ', $e->getMessage(), PHP_EOL;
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



$apiInstance = new FlowHunt\Api\V3Api(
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
    echo 'Exception when calling V3Api->fireChatHookV3: ', $e->getMessage(), PHP_EOL;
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

## `fireSessionClosed()`

```php
fireSessionClosed($flow_id, $session_id, $workspace_id): \FlowHunt\Model\ManualSessionClosedResponse
```

Fire Session Closed

Manually fire the SessionClosed trigger for a live session.  Used from the flow-editor playground so authors can iterate on their close-session branch without waiting ~3h for the natural idle timer.  Behaviour: - Loads the DRAFT branch of the flow (the version being authored). - Validates the flow contains a SessionClosed trigger node. - Validates the session exists in Redis and belongs to the workspace. - Rejects (409) when the session is already suppressed/escalated. - Rejects (400) with the engine's own reason when the close cannot   start (an invalid DRAFT graph, or a workflow that fails to start),   and leaves the session unsuppressed so a re-fire is not a false 409. - Revokes the pending Celery close-session task. - Marks the session ``session_close_suppressed`` so the scheduled task   cannot fire after this manual run. - Synchronously starts the close-session execution; the actual branch   output streams via the regular session event channel.  Args:     workspace_id: The workspace ID.     flow_id: The flow whose SessionClosed branch should fire.     session_id: The live session id to close.     flow_v3_controller: Injected controller.     user: Current authenticated user (must have UPDATE permission on         the workspace).  Returns:     ManualSessionClosedResponse with run_id and pending status.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\V3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$flow_id = 'flow_id_example'; // string
$session_id = 'session_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->fireSessionClosed($flow_id, $session_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling V3Api->fireSessionClosed: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
| **session_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\ManualSessionClosedResponse**](../Model/ManualSessionClosedResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAllComponentsV3()`

```php
getAllComponentsV3(): array<string,mixed>
```

Get All Components V3

Get all v3 components with full metadata, organized by category.  Returns V2-compatible component structure with rich metadata including: - display_name, description, icon - Parameter definitions with types, defaults, UI field types - Output field definitions - Category organization  This endpoint is compatible with the v2 flow editor UI.  Args:     flow_v3_controller: Injected controller     user: Current authenticated user  Returns:     Dict mapping category names to component definitions.     Example: {\"inputs\": {\"ChatInput\": {...}}, \"llms\": {\"OpenAILLM\": {...}}}

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\V3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->getAllComponentsV3();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling V3Api->getAllComponentsV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**array<string,mixed>**

### Authorization

No authorization required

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



$apiInstance = new FlowHunt\Api\V3Api(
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
    echo 'Exception when calling V3Api->getArtefactContentV3: ', $e->getMessage(), PHP_EOL;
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



$apiInstance = new FlowHunt\Api\V3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$x_fh_session_id = 'x_fh_session_id_example'; // string

try {
    $result = $apiInstance->getAttachmentsV3($x_fh_session_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling V3Api->getAttachmentsV3: ', $e->getMessage(), PHP_EOL;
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

## `getTool()`

```php
getTool($step_name, $workspace_id): \FlowHunt\Model\V3ToolResponse
```

Get Tool

Get a specific tool with full parameter details.  Returns detailed information about a tool including all parameters that can be configured or locked.  Args:     workspace_id: The workspace ID     step_name: The step name to retrieve     tools_controller: Injected controller     user: Current authenticated user  Returns:     V3ToolResponse with full tool details  Raises:     404: If tool not found

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\V3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$step_name = 'step_name_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getTool($step_name, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling V3Api->getTool: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **step_name** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\V3ToolResponse**](../Model/V3ToolResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getV3Components()`

```php
getV3Components(): array<string,mixed>
```

Get V3 Components

Get list of v3-compatible components.  Args:     flow_v3_controller: Injected controller     user: Current authenticated user  Returns:     Dict with list of registered v3 components and count

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\V3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->getV3Components();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling V3Api->getV3Components: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**array<string,mixed>**

### Authorization

No authorization required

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



$apiInstance = new FlowHunt\Api\V3Api(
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
    echo 'Exception when calling V3Api->goBackV3: ', $e->getMessage(), PHP_EOL;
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



$apiInstance = new FlowHunt\Api\V3Api(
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
    echo 'Exception when calling V3Api->invokeFlowResponseV3: ', $e->getMessage(), PHP_EOL;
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



$apiInstance = new FlowHunt\Api\V3Api(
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
    echo 'Exception when calling V3Api->invokeSearchV3: ', $e->getMessage(), PHP_EOL;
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

## `invokeV3FlowAssistantResponse()`

```php
invokeV3FlowAssistantResponse($session_id, $flow_assistant_invoke_request): \FlowHunt\Model\FlowSessionInvocationResponse
```

Invoke V3 Flow Assistant Response

Start an assistant invocation.  Returns immediately - client polls for events via invocation_response endpoint.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\V3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$session_id = 'session_id_example'; // string
$flow_assistant_invoke_request = new \FlowHunt\Model\FlowAssistantInvokeRequest(); // \FlowHunt\Model\FlowAssistantInvokeRequest

try {
    $result = $apiInstance->invokeV3FlowAssistantResponse($session_id, $flow_assistant_invoke_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling V3Api->invokeV3FlowAssistantResponse: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **session_id** | **string**|  | |
| **flow_assistant_invoke_request** | [**\FlowHunt\Model\FlowAssistantInvokeRequest**](../Model/FlowAssistantInvokeRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowSessionInvocationResponse**](../Model/FlowSessionInvocationResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listTools()`

```php
listTools($workspace_id, $search, $category): \FlowHunt\Model\V3ToolListResponse
```

List Tools

List all available V3 tools.  Returns a list of tools that can be used with AI Agents. Supports optional search and category filtering.  Args:     workspace_id: The workspace ID     search: Optional search query     category: Optional category filter     tools_controller: Injected controller     user: Current authenticated user  Returns:     V3ToolListResponse with list of available tools

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\V3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$workspace_id = 'workspace_id_example'; // string
$search = 'search_example'; // string | Search query for tool name, description, or category
$category = 'category_example'; // string | Filter by category

try {
    $result = $apiInstance->listTools($workspace_id, $search, $category);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling V3Api->listTools: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **search** | **string**| Search query for tool name, description, or category | [optional] |
| **category** | **string**| Filter by category | [optional] |

### Return type

[**\FlowHunt\Model\V3ToolListResponse**](../Model/V3ToolListResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `migrateFlowToV3()`

```php
migrateFlowToV3($flow_id, $workspace_id, $force, $remove_incompatible): \FlowHunt\Model\FlowDetailResponse
```

Migrate Flow To V3

Migrate a v2 flow to v3 engine.  This endpoint: 1. Validates that all components in the flow are v3-compatible 2. Creates a new draft version of the flow with engine_version='v3' 3. Returns the migrated flow details  Args:     workspace_id: The workspace ID     flow_id: The flow ID to migrate     force: If True, skip compatibility check (dangerous!)     remove_incompatible: If True, remove incompatible components instead of failing     flow_v3_controller: Injected controller     user: Current authenticated user  Returns:     FlowDetailResponse with the migrated flow

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\V3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$flow_id = 'flow_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$force = false; // bool | Skip compatibility check if True
$remove_incompatible = false; // bool | Remove incompatible components instead of failing

try {
    $result = $apiInstance->migrateFlowToV3($flow_id, $workspace_id, $force, $remove_incompatible);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling V3Api->migrateFlowToV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **force** | **bool**| Skip compatibility check if True | [optional] [default to false] |
| **remove_incompatible** | **bool**| Remove incompatible components instead of failing | [optional] [default to false] |

### Return type

[**\FlowHunt\Model\FlowDetailResponse**](../Model/FlowDetailResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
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



$apiInstance = new FlowHunt\Api\V3Api(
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
    echo 'Exception when calling V3Api->pollFlowResponseV3: ', $e->getMessage(), PHP_EOL;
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

## `pollUiElementAssistant()`

```php
pollUiElementAssistant($session_id, $from_timestamp, $workspace_id): \FlowHunt\Model\FlowSessionEvent[]
```

Poll Ui Element Assistant

Poll the UI element assistant's events after the given timestamp.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\V3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$session_id = 'session_id_example'; // string
$from_timestamp = 56; // int
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->pollUiElementAssistant($session_id, $from_timestamp, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling V3Api->pollUiElementAssistant: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **session_id** | **string**|  | |
| **from_timestamp** | **int**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\FlowSessionEvent[]**](../Model/FlowSessionEvent.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `pollV3FlowAssistantResponse()`

```php
pollV3FlowAssistantResponse($session_id, $from_timestamp): \FlowHunt\Model\FlowSessionEvent[]
```

Poll V3 Flow Assistant Response

Poll for events after the given timestamp.  Used by client to receive streamed responses from the assistant.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\V3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$session_id = 'session_id_example'; // string
$from_timestamp = 56; // int

try {
    $result = $apiInstance->pollV3FlowAssistantResponse($session_id, $from_timestamp);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling V3Api->pollV3FlowAssistantResponse: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **session_id** | **string**|  | |
| **from_timestamp** | **int**|  | |

### Return type

[**\FlowHunt\Model\FlowSessionEvent[]**](../Model/FlowSessionEvent.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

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



$apiInstance = new FlowHunt\Api\V3Api(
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
    echo 'Exception when calling V3Api->resumeHookV3: ', $e->getMessage(), PHP_EOL;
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

## `startUiElementAssistant()`

```php
startUiElementAssistant($workspace_id, $ui_element_assistant_request): \FlowHunt\Model\FlowSessionResponse
```

Start Ui Element Assistant

Start writing a UI Element step's element from a description.  Returns immediately - client polls the events endpoint for the element.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\V3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$ui_element_assistant_request = new \FlowHunt\Model\UiElementAssistantRequest(); // \FlowHunt\Model\UiElementAssistantRequest

try {
    $result = $apiInstance->startUiElementAssistant($workspace_id, $ui_element_assistant_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling V3Api->startUiElementAssistant: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **ui_element_assistant_request** | [**\FlowHunt\Model\UiElementAssistantRequest**](../Model/UiElementAssistantRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowSessionResponse**](../Model/FlowSessionResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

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



$apiInstance = new FlowHunt\Api\V3Api(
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
    echo 'Exception when calling V3Api->updateSessionVariablesV3: ', $e->getMessage(), PHP_EOL;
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



$apiInstance = new FlowHunt\Api\V3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$x_fh_session_id = 'x_fh_session_id_example'; // string
$file = 'file_example'; // string

try {
    $result = $apiInstance->uploadAttachmentsV3($x_fh_session_id, $file);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling V3Api->uploadAttachmentsV3: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **x_fh_session_id** | **string**|  | |
| **file** | **string**|  | |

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

## `validateComponent()`

```php
validateComponent($component_id, $component_validate_request): \FlowHunt\Model\ComponentValidationResponse
```

Validate Component

Validate a V3 component configuration.  Validates that all required parameters have values and performs any component-specific validation rules.  Args:     component_id: The component type to validate (e.g., \"OpenAILLM\")     request: Request body with template values     flow_v3_controller: Injected controller     user: Current authenticated user  Returns:     ComponentValidationResponse with is_valid flag and error list

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\V3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$component_id = 'component_id_example'; // string
$component_validate_request = new \FlowHunt\Model\ComponentValidateRequest(); // \FlowHunt\Model\ComponentValidateRequest

try {
    $result = $apiInstance->validateComponent($component_id, $component_validate_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling V3Api->validateComponent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **component_id** | **string**|  | |
| **component_validate_request** | [**\FlowHunt\Model\ComponentValidateRequest**](../Model/ComponentValidateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ComponentValidationResponse**](../Model/ComponentValidationResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `validateFlow()`

```php
validateFlow($flow_validate_request): \FlowHunt\Model\FlowValidationResponse
```

Validate Flow

Validate an entire V3 flow before publishing.  Validates all nodes in the flow, checking that required parameters have values and all component configurations are valid.  Args:     request: Request body with list of nodes to validate     flow_v3_controller: Injected controller     user: Current authenticated user  Returns:     FlowValidationResponse with is_valid flag and list of errors     including node_id and component_type for each error

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\V3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$flow_validate_request = new \FlowHunt\Model\FlowValidateRequest(); // \FlowHunt\Model\FlowValidateRequest

try {
    $result = $apiInstance->validateFlow($flow_validate_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling V3Api->validateFlow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_validate_request** | [**\FlowHunt\Model\FlowValidateRequest**](../Model/FlowValidateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\FlowValidationResponse**](../Model/FlowValidationResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
