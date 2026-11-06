# FlowHunt\AIStudioOnboardingApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**generateAistudioSystemPrompt()**](AIStudioOnboardingApi.md#generateAistudioSystemPrompt) | **POST** /v2/aistudio/onboarding/generate-system-prompt | Generate Aistudio System Prompt |


## `generateAistudioSystemPrompt()`

```php
generateAistudioSystemPrompt($workspace_id, $ai_studio_system_prompt_generate_request): \FlowHunt\Model\AIStudioSystemPromptResponse
```

Generate Aistudio System Prompt

Write a chatbot's system prompt from the wizard's answers (not persisted).  On any fetch/model failure we return 502 so the client can fall back to a hand-written prompt.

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


$apiInstance = new FlowHunt\Api\AIStudioOnboardingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$ai_studio_system_prompt_generate_request = new \FlowHunt\Model\AIStudioSystemPromptGenerateRequest(); // \FlowHunt\Model\AIStudioSystemPromptGenerateRequest

try {
    $result = $apiInstance->generateAistudioSystemPrompt($workspace_id, $ai_studio_system_prompt_generate_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIStudioOnboardingApi->generateAistudioSystemPrompt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **ai_studio_system_prompt_generate_request** | [**\FlowHunt\Model\AIStudioSystemPromptGenerateRequest**](../Model/AIStudioSystemPromptGenerateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AIStudioSystemPromptResponse**](../Model/AIStudioSystemPromptResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
