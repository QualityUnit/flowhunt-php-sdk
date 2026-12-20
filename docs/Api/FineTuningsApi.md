# FlowHunt\FineTuningsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**deleteFileFt()**](FineTuningsApi.md#deleteFileFt) | **DELETE** /v2/photo_ai/files/{file_key} | Delete File Ft |
| [**generateImagePrompt()**](FineTuningsApi.md#generateImagePrompt) | **POST** /v2/photo_ai/inference/images/generate-prompt | Generate Image Prompt |
| [**generateImages()**](FineTuningsApi.md#generateImages) | **POST** /v2/photo_ai/inference/images | Generate Images |
| [**getFileFt()**](FineTuningsApi.md#getFileFt) | **GET** /v2/photo_ai/files/{file_key} | Get File Ft |
| [**getInferenceResults()**](FineTuningsApi.md#getInferenceResults) | **GET** /v2/photo_ai/inference/results/{inference_id} | Get Inference Results |
| [**handleReplicateInferenceWebhook()**](FineTuningsApi.md#handleReplicateInferenceWebhook) | **POST** /v2/photo_ai/webhooks/replicate/inference | Handle Replicate Inference Webhook |
| [**searchInferenceHistory()**](FineTuningsApi.md#searchInferenceHistory) | **POST** /v2/photo_ai/inference/history | Search Inference History |
| [**uploadGeneratedVideoToVimeo()**](FineTuningsApi.md#uploadGeneratedVideoToVimeo) | **POST** /v2/photo_ai/inference/upload-to-vimeo | Upload Generated Video To Vimeo |
| [**uploadImageFt()**](FineTuningsApi.md#uploadImageFt) | **POST** /v2/photo_ai/files/{ft_type}/upload | Upload Image Ft |


## `deleteFileFt()`

```php
deleteFileFt($file_key, $workspace_id, $file_type): mixed
```

Delete File Ft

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


$apiInstance = new FlowHunt\Api\FineTuningsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$file_key = 'file_key_example'; // string
$workspace_id = 'workspace_id_example'; // string
$file_type = new \FlowHunt\Model\\FlowHunt\Model\InferenceFileType(); // \FlowHunt\Model\InferenceFileType

try {
    $result = $apiInstance->deleteFileFt($file_key, $workspace_id, $file_type);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FineTuningsApi->deleteFileFt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **file_key** | **string**|  | |
| **workspace_id** | **string**|  | |
| **file_type** | [**\FlowHunt\Model\InferenceFileType**](../Model/.md)|  | |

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

## `generateImagePrompt()`

```php
generateImagePrompt($workspace_id, $image_prompt_generation_request): \FlowHunt\Model\ImagePromptResponse
```

Generate Image Prompt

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


$apiInstance = new FlowHunt\Api\FineTuningsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$image_prompt_generation_request = new \FlowHunt\Model\ImagePromptGenerationRequest(); // \FlowHunt\Model\ImagePromptGenerationRequest

try {
    $result = $apiInstance->generateImagePrompt($workspace_id, $image_prompt_generation_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FineTuningsApi->generateImagePrompt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **image_prompt_generation_request** | [**\FlowHunt\Model\ImagePromptGenerationRequest**](../Model/ImagePromptGenerationRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ImagePromptResponse**](../Model/ImagePromptResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `generateImages()`

```php
generateImages($workspace_id, $image_inference_request): \FlowHunt\Model\ImageInferenceScheduleResponse
```

Generate Images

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


$apiInstance = new FlowHunt\Api\FineTuningsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$image_inference_request = new \FlowHunt\Model\ImageInferenceRequest(); // \FlowHunt\Model\ImageInferenceRequest

try {
    $result = $apiInstance->generateImages($workspace_id, $image_inference_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FineTuningsApi->generateImages: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **image_inference_request** | [**\FlowHunt\Model\ImageInferenceRequest**](../Model/ImageInferenceRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ImageInferenceScheduleResponse**](../Model/ImageInferenceScheduleResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getFileFt()`

```php
getFileFt($file_key, $workspace_id, $file_type): mixed
```

Get File Ft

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


$apiInstance = new FlowHunt\Api\FineTuningsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$file_key = 'file_key_example'; // string
$workspace_id = 'workspace_id_example'; // string
$file_type = new \FlowHunt\Model\\FlowHunt\Model\InferenceFileType(); // \FlowHunt\Model\InferenceFileType

try {
    $result = $apiInstance->getFileFt($file_key, $workspace_id, $file_type);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FineTuningsApi->getFileFt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **file_key** | **string**|  | |
| **workspace_id** | **string**|  | |
| **file_type** | [**\FlowHunt\Model\InferenceFileType**](../Model/.md)|  | |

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

## `getInferenceResults()`

```php
getInferenceResults($inference_id, $workspace_id): \FlowHunt\Model\ImageInferenceResultResponse
```

Get Inference Results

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


$apiInstance = new FlowHunt\Api\FineTuningsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$inference_id = 'inference_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getInferenceResults($inference_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FineTuningsApi->getInferenceResults: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **inference_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\ImageInferenceResultResponse**](../Model/ImageInferenceResultResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `handleReplicateInferenceWebhook()`

```php
handleReplicateInferenceWebhook($workspace_id, $inference_id): \FlowHunt\Model\Completed
```

Handle Replicate Inference Webhook

Receive Replicate ``completed`` events for async video/image predictions.  Public, unauthenticated endpoint — protected by Replicate's Svix HMAC over the raw request body. On signature mismatch we return 401 without touching the inference row so a spoofed caller cannot mark a pending inference SUCCESS or trigger a spurious charge.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\FineTuningsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$workspace_id = 'workspace_id_example'; // string
$inference_id = 'inference_id_example'; // string

try {
    $result = $apiInstance->handleReplicateInferenceWebhook($workspace_id, $inference_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FineTuningsApi->handleReplicateInferenceWebhook: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **inference_id** | **string**|  | |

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

## `searchInferenceHistory()`

```php
searchInferenceHistory($workspace_id, $inference_history_search_request): \FlowHunt\Model\ImageInferenceScrollResponse
```

Search Inference History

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


$apiInstance = new FlowHunt\Api\FineTuningsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$inference_history_search_request = new \FlowHunt\Model\InferenceHistorySearchRequest(); // \FlowHunt\Model\InferenceHistorySearchRequest

try {
    $result = $apiInstance->searchInferenceHistory($workspace_id, $inference_history_search_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FineTuningsApi->searchInferenceHistory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **inference_history_search_request** | [**\FlowHunt\Model\InferenceHistorySearchRequest**](../Model/InferenceHistorySearchRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ImageInferenceScrollResponse**](../Model/ImageInferenceScrollResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `uploadGeneratedVideoToVimeo()`

```php
uploadGeneratedVideoToVimeo($workspace_id, $vimeo_upload_request): \FlowHunt\Model\VimeoUploadResponse
```

Upload Generated Video To Vimeo

Upload a generated video to the workspace's connected Vimeo account.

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


$apiInstance = new FlowHunt\Api\FineTuningsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$vimeo_upload_request = new \FlowHunt\Model\VimeoUploadRequest(); // \FlowHunt\Model\VimeoUploadRequest

try {
    $result = $apiInstance->uploadGeneratedVideoToVimeo($workspace_id, $vimeo_upload_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FineTuningsApi->uploadGeneratedVideoToVimeo: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **vimeo_upload_request** | [**\FlowHunt\Model\VimeoUploadRequest**](../Model/VimeoUploadRequest.md)|  | |

### Return type

[**\FlowHunt\Model\VimeoUploadResponse**](../Model/VimeoUploadResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `uploadImageFt()`

```php
uploadImageFt($ft_type, $workspace_id, $file): \FlowHunt\Model\FileUploadResponse
```

Upload Image Ft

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


$apiInstance = new FlowHunt\Api\FineTuningsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$ft_type = new \FlowHunt\Model\\FlowHunt\Model\FTType(); // \FlowHunt\Model\FTType
$workspace_id = 'workspace_id_example'; // string
$file = '/path/to/file.txt'; // \SplFileObject

try {
    $result = $apiInstance->uploadImageFt($ft_type, $workspace_id, $file);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FineTuningsApi->uploadImageFt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ft_type** | [**\FlowHunt\Model\FTType**](../Model/.md)|  | |
| **workspace_id** | **string**|  | |
| **file** | **\SplFileObject****\SplFileObject**|  | |

### Return type

[**\FlowHunt\Model\FileUploadResponse**](../Model/FileUploadResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
