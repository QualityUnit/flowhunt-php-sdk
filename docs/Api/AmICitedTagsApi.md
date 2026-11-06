# FlowHunt\AmICitedTagsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createAmicitedTag()**](AmICitedTagsApi.md#createAmicitedTag) | **POST** /v2/amicited/tags | Create Amicited Tag |
| [**deleteAmicitedTag()**](AmICitedTagsApi.md#deleteAmicitedTag) | **DELETE** /v2/amicited/tags/{tag_id} | Delete Amicited Tag |
| [**listAmicitedTags()**](AmICitedTagsApi.md#listAmicitedTags) | **GET** /v2/amicited/tags | List Amicited Tags |
| [**updateAmicitedTag()**](AmICitedTagsApi.md#updateAmicitedTag) | **PUT** /v2/amicited/tags/{tag_id} | Update Amicited Tag |


## `createAmicitedTag()`

```php
createAmicitedTag($workspace_id, $am_i_cited_tag_create_request): \FlowHunt\Model\AmICitedTagResponse
```

Create Amicited Tag

Create a new AmICited tag.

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


$apiInstance = new FlowHunt\Api\AmICitedTagsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_tag_create_request = new \FlowHunt\Model\AmICitedTagCreateRequest(); // \FlowHunt\Model\AmICitedTagCreateRequest

try {
    $result = $apiInstance->createAmicitedTag($workspace_id, $am_i_cited_tag_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedTagsApi->createAmicitedTag: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **am_i_cited_tag_create_request** | [**\FlowHunt\Model\AmICitedTagCreateRequest**](../Model/AmICitedTagCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedTagResponse**](../Model/AmICitedTagResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteAmicitedTag()`

```php
deleteAmicitedTag($tag_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Amicited Tag

Delete an AmICited tag.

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


$apiInstance = new FlowHunt\Api\AmICitedTagsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$tag_id = 'tag_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->deleteAmicitedTag($tag_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedTagsApi->deleteAmicitedTag: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tag_id** | **string**|  | |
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

## `listAmicitedTags()`

```php
listAmicitedTags($workspace_id, $domain_hash): \FlowHunt\Model\AmICitedTagResponse[]
```

List Amicited Tags

List all AmICited tags for the given workspace + domain.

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


$apiInstance = new FlowHunt\Api\AmICitedTagsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_hash = 'domain_hash_example'; // string | AmICitedDomain hash to filter tags by.

try {
    $result = $apiInstance->listAmicitedTags($workspace_id, $domain_hash);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedTagsApi->listAmicitedTags: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_hash** | **string**| AmICitedDomain hash to filter tags by. | |

### Return type

[**\FlowHunt\Model\AmICitedTagResponse[]**](../Model/AmICitedTagResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateAmicitedTag()`

```php
updateAmicitedTag($tag_id, $workspace_id, $am_i_cited_tag_update_request): \FlowHunt\Model\AmICitedTagResponse
```

Update Amicited Tag

Update an AmICited tag.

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


$apiInstance = new FlowHunt\Api\AmICitedTagsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$tag_id = 'tag_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_tag_update_request = new \FlowHunt\Model\AmICitedTagUpdateRequest(); // \FlowHunt\Model\AmICitedTagUpdateRequest

try {
    $result = $apiInstance->updateAmicitedTag($tag_id, $workspace_id, $am_i_cited_tag_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedTagsApi->updateAmicitedTag: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tag_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **am_i_cited_tag_update_request** | [**\FlowHunt\Model\AmICitedTagUpdateRequest**](../Model/AmICitedTagUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedTagResponse**](../Model/AmICitedTagResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
