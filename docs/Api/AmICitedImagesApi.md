# FlowHunt\AmICitedImagesApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**generateAmicitedImages()**](AmICitedImagesApi.md#generateAmicitedImages) | **POST** /v2/amicited/images/generate | Generate Amicited Images |


## `generateAmicitedImages()`

```php
generateAmicitedImages($workspace_id, $am_i_cited_image_generate_request): \FlowHunt\Model\AmICitedImageGenerateResponse
```

Generate Amicited Images

Generate images with Photomatic AI; spends PhotoAI credits.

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


$apiInstance = new FlowHunt\Api\AmICitedImagesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_image_generate_request = new \FlowHunt\Model\AmICitedImageGenerateRequest(); // \FlowHunt\Model\AmICitedImageGenerateRequest

try {
    $result = $apiInstance->generateAmicitedImages($workspace_id, $am_i_cited_image_generate_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedImagesApi->generateAmicitedImages: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_image_generate_request** | [**\FlowHunt\Model\AmICitedImageGenerateRequest**](../Model/AmICitedImageGenerateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedImageGenerateResponse**](../Model/AmICitedImageGenerateResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
