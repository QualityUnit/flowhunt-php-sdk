# FlowHunt\AmICitedKeywordListsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**addKeywordsToList()**](AmICitedKeywordListsApi.md#addKeywordsToList) | **POST** /v2/amicited/keyword-lists/{list_id}/keywords | Add Keywords To List |
| [**createKeywordList()**](AmICitedKeywordListsApi.md#createKeywordList) | **POST** /v2/amicited/keyword-lists | Create Keyword List |
| [**deleteKeywordList()**](AmICitedKeywordListsApi.md#deleteKeywordList) | **DELETE** /v2/amicited/keyword-lists/{list_id} | Delete Keyword List |
| [**getKeywordList()**](AmICitedKeywordListsApi.md#getKeywordList) | **GET** /v2/amicited/keyword-lists/{list_id} | Get Keyword List |
| [**listKeywordLists()**](AmICitedKeywordListsApi.md#listKeywordLists) | **GET** /v2/amicited/keyword-lists | List Keyword Lists |
| [**removeKeywordsFromList()**](AmICitedKeywordListsApi.md#removeKeywordsFromList) | **POST** /v2/amicited/keyword-lists/{list_id}/keywords/remove | Remove Keywords From List |
| [**updateKeywordList()**](AmICitedKeywordListsApi.md#updateKeywordList) | **PATCH** /v2/amicited/keyword-lists/{list_id} | Update Keyword List |


## `addKeywordsToList()`

```php
addKeywordsToList($list_id, $keyword_list_add_request): \FlowHunt\Model\KeywordListDetailResponse
```

Add Keywords To List

Add researched keywords to a list, up to 1000 in total.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordListsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$list_id = 'list_id_example'; // string
$keyword_list_add_request = new \FlowHunt\Model\KeywordListAddRequest(); // \FlowHunt\Model\KeywordListAddRequest

try {
    $result = $apiInstance->addKeywordsToList($list_id, $keyword_list_add_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordListsApi->addKeywordsToList: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **list_id** | **string**|  | |
| **keyword_list_add_request** | [**\FlowHunt\Model\KeywordListAddRequest**](../Model/KeywordListAddRequest.md)|  | |

### Return type

[**\FlowHunt\Model\KeywordListDetailResponse**](../Model/KeywordListDetailResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createKeywordList()`

```php
createKeywordList($keyword_list_create_request): \FlowHunt\Model\KeywordListDetailResponse
```

Create Keyword List

Save a new list, private unless shared, with optional keywords.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordListsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$keyword_list_create_request = new \FlowHunt\Model\KeywordListCreateRequest(); // \FlowHunt\Model\KeywordListCreateRequest

try {
    $result = $apiInstance->createKeywordList($keyword_list_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordListsApi->createKeywordList: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **keyword_list_create_request** | [**\FlowHunt\Model\KeywordListCreateRequest**](../Model/KeywordListCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\KeywordListDetailResponse**](../Model/KeywordListDetailResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteKeywordList()`

```php
deleteKeywordList($list_id, $workspace_id, $domain_id)
```

Delete Keyword List

Delete a list with its keywords.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordListsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$list_id = 'list_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string

try {
    $apiInstance->deleteKeywordList($list_id, $workspace_id, $domain_id);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordListsApi->deleteKeywordList: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **list_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |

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

## `getKeywordList()`

```php
getKeywordList($list_id, $workspace_id, $domain_id): \FlowHunt\Model\KeywordListDetailResponse
```

Get Keyword List

Return one list with its keywords.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordListsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$list_id = 'list_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string

try {
    $result = $apiInstance->getKeywordList($list_id, $workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordListsApi->getKeywordList: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **list_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\KeywordListDetailResponse**](../Model/KeywordListDetailResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listKeywordLists()`

```php
listKeywordLists($workspace_id, $domain_id): \FlowHunt\Model\KeywordListsResponse
```

List Keyword Lists

Return the shared lists and the caller's own on the domain.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordListsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string

try {
    $result = $apiInstance->listKeywordLists($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordListsApi->listKeywordLists: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\KeywordListsResponse**](../Model/KeywordListsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `removeKeywordsFromList()`

```php
removeKeywordsFromList($list_id, $keyword_list_remove_request): \FlowHunt\Model\KeywordListDetailResponse
```

Remove Keywords From List

Remove keywords from a list.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordListsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$list_id = 'list_id_example'; // string
$keyword_list_remove_request = new \FlowHunt\Model\KeywordListRemoveRequest(); // \FlowHunt\Model\KeywordListRemoveRequest

try {
    $result = $apiInstance->removeKeywordsFromList($list_id, $keyword_list_remove_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordListsApi->removeKeywordsFromList: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **list_id** | **string**|  | |
| **keyword_list_remove_request** | [**\FlowHunt\Model\KeywordListRemoveRequest**](../Model/KeywordListRemoveRequest.md)|  | |

### Return type

[**\FlowHunt\Model\KeywordListDetailResponse**](../Model/KeywordListDetailResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateKeywordList()`

```php
updateKeywordList($list_id, $keyword_list_update_request): \FlowHunt\Model\KeywordListSummaryResponse
```

Update Keyword List

Rename, star or (creator only) share a list; a star shows for everyone.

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


$apiInstance = new FlowHunt\Api\AmICitedKeywordListsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$list_id = 'list_id_example'; // string
$keyword_list_update_request = new \FlowHunt\Model\KeywordListUpdateRequest(); // \FlowHunt\Model\KeywordListUpdateRequest

try {
    $result = $apiInstance->updateKeywordList($list_id, $keyword_list_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedKeywordListsApi->updateKeywordList: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **list_id** | **string**|  | |
| **keyword_list_update_request** | [**\FlowHunt\Model\KeywordListUpdateRequest**](../Model/KeywordListUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\KeywordListSummaryResponse**](../Model/KeywordListSummaryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
