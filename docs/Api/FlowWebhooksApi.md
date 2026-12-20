# FlowHunt\FlowWebhooksApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**executeThirdPartyWebhook()**](FlowWebhooksApi.md#executeThirdPartyWebhook) | **POST** /v2/flows/webhooks/third_party_integrations/{trigger_type} | Execute Third Party Webhook |
| [**executeWebhook()**](FlowWebhooksApi.md#executeWebhook) | **POST** /v2/flows/webhooks/{chatbot_id} | Execute Webhook |
| [**executeWebhookFromFlow()**](FlowWebhooksApi.md#executeWebhookFromFlow) | **POST** /v2/flows/webhooks/from_flow/{flow_id} | Execute Webhook From Flow |
| [**executeWebhookTriggerGet()**](FlowWebhooksApi.md#executeWebhookTriggerGet) | **GET** /v2/flows/webhooks/trigger/{webhook_id} | Execute Webhook Trigger Get |
| [**executeWebhookTriggerPost()**](FlowWebhooksApi.md#executeWebhookTriggerPost) | **POST** /v2/flows/webhooks/trigger/{webhook_id} | Execute Webhook Trigger Post |
| [**getInstallationMetadata()**](FlowWebhooksApi.md#getInstallationMetadata) | **GET** /v2/flows/webhooks/third_party_integrations/installation_metadata | Get Installation Metadata |
| [**listWebhookTriggerUrls()**](FlowWebhooksApi.md#listWebhookTriggerUrls) | **GET** /v2/flows/webhooks/trigger_urls/{flow_id} | List Webhook Trigger Urls |
| [**rotateWebhookTriggerUrl()**](FlowWebhooksApi.md#rotateWebhookTriggerUrl) | **POST** /v2/flows/webhooks/trigger_urls/{flow_id}/rotate | Rotate Webhook Trigger Url |


## `executeThirdPartyWebhook()`

```php
executeThirdPartyWebhook($trigger_type): mixed
```

Execute Third Party Webhook

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowWebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$trigger_type = new \FlowHunt\Model\\FlowHunt\Model\TriggerType(); // \FlowHunt\Model\TriggerType

try {
    $result = $apiInstance->executeThirdPartyWebhook($trigger_type);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowWebhooksApi->executeThirdPartyWebhook: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **trigger_type** | [**\FlowHunt\Model\TriggerType**](../Model/.md)|  | |

### Return type

**mixed**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `executeWebhook()`

```php
executeWebhook($chatbot_id, $workspace_id, $trigger_type): \FlowHunt\Model\FlowSessionInvocationResponse
```

Execute Webhook

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowWebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$chatbot_id = 'chatbot_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$trigger_type = new \FlowHunt\Model\\FlowHunt\Model\TriggerType(); // \FlowHunt\Model\TriggerType

try {
    $result = $apiInstance->executeWebhook($chatbot_id, $workspace_id, $trigger_type);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowWebhooksApi->executeWebhook: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **chatbot_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **trigger_type** | [**\FlowHunt\Model\TriggerType**](../Model/.md)|  | |

### Return type

[**\FlowHunt\Model\FlowSessionInvocationResponse**](../Model/FlowSessionInvocationResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `executeWebhookFromFlow()`

```php
executeWebhookFromFlow($flow_id, $workspace_id, $trigger_type): \FlowHunt\Model\FlowSessionInvocationResponse
```

Execute Webhook From Flow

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


$apiInstance = new FlowHunt\Api\FlowWebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$flow_id = 'flow_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$trigger_type = new \FlowHunt\Model\\FlowHunt\Model\TriggerType(); // \FlowHunt\Model\TriggerType

try {
    $result = $apiInstance->executeWebhookFromFlow($flow_id, $workspace_id, $trigger_type);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowWebhooksApi->executeWebhookFromFlow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **trigger_type** | [**\FlowHunt\Model\TriggerType**](../Model/.md)|  | |

### Return type

[**\FlowHunt\Model\FlowSessionInvocationResponse**](../Model/FlowSessionInvocationResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `executeWebhookTriggerGet()`

```php
executeWebhookTriggerGet($webhook_id, $workspace_id): mixed
```

Execute Webhook Trigger Get

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowWebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$webhook_id = 'webhook_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->executeWebhookTriggerGet($webhook_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowWebhooksApi->executeWebhookTriggerGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **webhook_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

**mixed**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `executeWebhookTriggerPost()`

```php
executeWebhookTriggerPost($webhook_id, $workspace_id): mixed
```

Execute Webhook Trigger Post

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowWebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$webhook_id = 'webhook_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->executeWebhookTriggerPost($webhook_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowWebhooksApi->executeWebhookTriggerPost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **webhook_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

**mixed**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getInstallationMetadata()`

```php
getInstallationMetadata($workspace_id, $flow_id, $app_id, $trigger_type): array<string,mixed>
```

Get Installation Metadata

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FlowWebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$workspace_id = 'workspace_id_example'; // string
$flow_id = 'flow_id_example'; // string
$app_id = 'app_id_example'; // string
$trigger_type = 'trigger_type_example'; // string

try {
    $result = $apiInstance->getInstallationMetadata($workspace_id, $flow_id, $app_id, $trigger_type);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowWebhooksApi->getInstallationMetadata: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **flow_id** | **string**|  | |
| **app_id** | **string**|  | |
| **trigger_type** | **string**|  | |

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

## `listWebhookTriggerUrls()`

```php
listWebhookTriggerUrls($flow_id, $workspace_id): \FlowHunt\Model\WebhookTriggerUrlResponse[]
```

List Webhook Trigger Urls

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


$apiInstance = new FlowHunt\Api\FlowWebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$flow_id = 'flow_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->listWebhookTriggerUrls($flow_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowWebhooksApi->listWebhookTriggerUrls: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\WebhookTriggerUrlResponse[]**](../Model/WebhookTriggerUrlResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `rotateWebhookTriggerUrl()`

```php
rotateWebhookTriggerUrl($flow_id, $workspace_id, $webhook_trigger_rotate_request): \FlowHunt\Model\WebhookTriggerUrlResponse
```

Rotate Webhook Trigger Url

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


$apiInstance = new FlowHunt\Api\FlowWebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$flow_id = 'flow_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$webhook_trigger_rotate_request = new \FlowHunt\Model\WebhookTriggerRotateRequest(); // \FlowHunt\Model\WebhookTriggerRotateRequest

try {
    $result = $apiInstance->rotateWebhookTriggerUrl($flow_id, $workspace_id, $webhook_trigger_rotate_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FlowWebhooksApi->rotateWebhookTriggerUrl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **flow_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **webhook_trigger_rotate_request** | [**\FlowHunt\Model\WebhookTriggerRotateRequest**](../Model/WebhookTriggerRotateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\WebhookTriggerUrlResponse**](../Model/WebhookTriggerUrlResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
