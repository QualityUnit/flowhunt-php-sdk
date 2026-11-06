# FlowHunt\WorkspaceModelsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**bulkDeleteWorkspaceModels()**](WorkspaceModelsApi.md#bulkDeleteWorkspaceModels) | **POST** /v2/workspace_models/delete | Bulk Delete Workspace Models |
| [**createWorkspaceModel()**](WorkspaceModelsApi.md#createWorkspaceModel) | **POST** /v2/workspace_models/create | Create Workspace Model |
| [**deleteWorkspaceModel()**](WorkspaceModelsApi.md#deleteWorkspaceModel) | **DELETE** /v2/workspace_models/{workspace_model_id} | Delete Workspace Model |
| [**getAvailableModels()**](WorkspaceModelsApi.md#getAvailableModels) | **GET** /v2/workspace_models/available | Get Available Models |
| [**searchWorkspaceModels()**](WorkspaceModelsApi.md#searchWorkspaceModels) | **POST** /v2/workspace_models/search | Search Workspace Models |
| [**setDefaultWorkspaceModel()**](WorkspaceModelsApi.md#setDefaultWorkspaceModel) | **POST** /v2/workspace_models/{workspace_model_id}/set-default | Set Default Workspace Model |
| [**updateWorkspaceModel()**](WorkspaceModelsApi.md#updateWorkspaceModel) | **PUT** /v2/workspace_models/{workspace_model_id} | Update Workspace Model |


## `bulkDeleteWorkspaceModels()`

```php
bulkDeleteWorkspaceModels($workspace_id, $workspace_model_bulk_delete_request): \FlowHunt\Model\Completed
```

Bulk Delete Workspace Models

Delete several workspace models in one request.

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


$apiInstance = new FlowHunt\Api\WorkspaceModelsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$workspace_model_bulk_delete_request = new \FlowHunt\Model\WorkspaceModelBulkDeleteRequest(); // \FlowHunt\Model\WorkspaceModelBulkDeleteRequest

try {
    $result = $apiInstance->bulkDeleteWorkspaceModels($workspace_id, $workspace_model_bulk_delete_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WorkspaceModelsApi->bulkDeleteWorkspaceModels: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **workspace_model_bulk_delete_request** | [**\FlowHunt\Model\WorkspaceModelBulkDeleteRequest**](../Model/WorkspaceModelBulkDeleteRequest.md)|  | |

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

## `createWorkspaceModel()`

```php
createWorkspaceModel($workspace_id, $workspace_model_create_request): \FlowHunt\Model\WorkspaceModelResponse
```

Create Workspace Model

Create a workspace model.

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


$apiInstance = new FlowHunt\Api\WorkspaceModelsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$workspace_model_create_request = new \FlowHunt\Model\WorkspaceModelCreateRequest(); // \FlowHunt\Model\WorkspaceModelCreateRequest

try {
    $result = $apiInstance->createWorkspaceModel($workspace_id, $workspace_model_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WorkspaceModelsApi->createWorkspaceModel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **workspace_model_create_request** | [**\FlowHunt\Model\WorkspaceModelCreateRequest**](../Model/WorkspaceModelCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\WorkspaceModelResponse**](../Model/WorkspaceModelResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteWorkspaceModel()`

```php
deleteWorkspaceModel($workspace_model_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Workspace Model

Delete a single workspace model.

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


$apiInstance = new FlowHunt\Api\WorkspaceModelsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_model_id = 'workspace_model_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->deleteWorkspaceModel($workspace_model_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WorkspaceModelsApi->deleteWorkspaceModel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_model_id** | **string**|  | |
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

## `getAvailableModels()`

```php
getAvailableModels($workspace_id): \FlowHunt\Model\AvailableModelsResponse
```

Get Available Models

Model catalog for the AI Agent / Deep Agent dropdown (workspace models + built-ins).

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


$apiInstance = new FlowHunt\Api\WorkspaceModelsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getAvailableModels($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WorkspaceModelsApi->getAvailableModels: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\AvailableModelsResponse**](../Model/AvailableModelsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchWorkspaceModels()`

```php
searchWorkspaceModels($workspace_id, $workspace_model_search_request): \FlowHunt\Model\WorkspaceModelResponse[]
```

Search Workspace Models

List the workspace's models, optionally filtered by name.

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


$apiInstance = new FlowHunt\Api\WorkspaceModelsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$workspace_model_search_request = new \FlowHunt\Model\WorkspaceModelSearchRequest(); // \FlowHunt\Model\WorkspaceModelSearchRequest

try {
    $result = $apiInstance->searchWorkspaceModels($workspace_id, $workspace_model_search_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WorkspaceModelsApi->searchWorkspaceModels: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **workspace_model_search_request** | [**\FlowHunt\Model\WorkspaceModelSearchRequest**](../Model/WorkspaceModelSearchRequest.md)|  | |

### Return type

[**\FlowHunt\Model\WorkspaceModelResponse[]**](../Model/WorkspaceModelResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setDefaultWorkspaceModel()`

```php
setDefaultWorkspaceModel($workspace_model_id, $workspace_id): \FlowHunt\Model\WorkspaceModelResponse
```

Set Default Workspace Model

Mark a workspace model as the workspace default for AI / Deep Agent.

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


$apiInstance = new FlowHunt\Api\WorkspaceModelsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_model_id = 'workspace_model_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->setDefaultWorkspaceModel($workspace_model_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WorkspaceModelsApi->setDefaultWorkspaceModel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_model_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\WorkspaceModelResponse**](../Model/WorkspaceModelResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateWorkspaceModel()`

```php
updateWorkspaceModel($workspace_model_id, $workspace_id, $workspace_model_update_request): \FlowHunt\Model\WorkspaceModelResponse
```

Update Workspace Model

Update an existing workspace model.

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


$apiInstance = new FlowHunt\Api\WorkspaceModelsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_model_id = 'workspace_model_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$workspace_model_update_request = new \FlowHunt\Model\WorkspaceModelUpdateRequest(); // \FlowHunt\Model\WorkspaceModelUpdateRequest

try {
    $result = $apiInstance->updateWorkspaceModel($workspace_model_id, $workspace_id, $workspace_model_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WorkspaceModelsApi->updateWorkspaceModel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_model_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **workspace_model_update_request** | [**\FlowHunt\Model\WorkspaceModelUpdateRequest**](../Model/WorkspaceModelUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\WorkspaceModelResponse**](../Model/WorkspaceModelResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
