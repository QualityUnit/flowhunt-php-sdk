# FlowHunt\AmICitedCMSApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createCmsContent()**](AmICitedCMSApi.md#createCmsContent) | **POST** /v2/amicited/cms/domains/{domain_id}/content | Create Cms Content |
| [**getCmsConnection()**](AmICitedCMSApi.md#getCmsConnection) | **GET** /v2/amicited/cms/domains/{domain_id}/connection | Get Cms Connection |
| [**getCmsContent()**](AmICitedCMSApi.md#getCmsContent) | **POST** /v2/amicited/cms/domains/{domain_id}/content/get | Get Cms Content |
| [**listCmsContent()**](AmICitedCMSApi.md#listCmsContent) | **POST** /v2/amicited/cms/domains/{domain_id}/content/search | List Cms Content |
| [**listCmsPostTypes()**](AmICitedCMSApi.md#listCmsPostTypes) | **GET** /v2/amicited/cms/domains/{domain_id}/post-types | List Cms Post Types |
| [**listCmsTaxonomyTerms()**](AmICitedCMSApi.md#listCmsTaxonomyTerms) | **POST** /v2/amicited/cms/domains/{domain_id}/taxonomy-terms | List Cms Taxonomy Terms |
| [**publishCmsContent()**](AmICitedCMSApi.md#publishCmsContent) | **POST** /v2/amicited/cms/domains/{domain_id}/content/{external_id}/publish | Publish Cms Content |
| [**setCmsSource()**](AmICitedCMSApi.md#setCmsSource) | **PUT** /v2/amicited/cms/domains/{domain_id}/source | Set Cms Source |


## `createCmsContent()`

```php
createCmsContent($domain_id, $workspace_id, $cms_content_create_request): \FlowHunt\Model\CmsWriteResponse
```

Create Cms Content

Create a page or post in the domain's CMS, as a draft by default.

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


$apiInstance = new FlowHunt\Api\AmICitedCMSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$cms_content_create_request = new \FlowHunt\Model\CmsContentCreateRequest(); // \FlowHunt\Model\CmsContentCreateRequest

try {
    $result = $apiInstance->createCmsContent($domain_id, $workspace_id, $cms_content_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedCMSApi->createCmsContent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **cms_content_create_request** | [**\FlowHunt\Model\CmsContentCreateRequest**](../Model/CmsContentCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\CmsWriteResponse**](../Model/CmsWriteResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCmsConnection()`

```php
getCmsConnection($domain_id, $workspace_id): \FlowHunt\Model\CmsConnectionResponse
```

Get Cms Connection

Return which CMS the domain is connected to.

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


$apiInstance = new FlowHunt\Api\AmICitedCMSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getCmsConnection($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedCMSApi->getCmsConnection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\CmsConnectionResponse**](../Model/CmsConnectionResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCmsContent()`

```php
getCmsContent($domain_id, $workspace_id, $cms_content_get_request): \FlowHunt\Model\CmsContentResponse
```

Get Cms Content

Return one item with its raw markup.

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


$apiInstance = new FlowHunt\Api\AmICitedCMSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$cms_content_get_request = new \FlowHunt\Model\CmsContentGetRequest(); // \FlowHunt\Model\CmsContentGetRequest

try {
    $result = $apiInstance->getCmsContent($domain_id, $workspace_id, $cms_content_get_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedCMSApi->getCmsContent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **cms_content_get_request** | [**\FlowHunt\Model\CmsContentGetRequest**](../Model/CmsContentGetRequest.md)|  | |

### Return type

[**\FlowHunt\Model\CmsContentResponse**](../Model/CmsContentResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listCmsContent()`

```php
listCmsContent($domain_id, $workspace_id, $cms_content_list_request): \FlowHunt\Model\CmsContentPageResponse
```

List Cms Content

Return one page of content ids of a type.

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


$apiInstance = new FlowHunt\Api\AmICitedCMSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$cms_content_list_request = new \FlowHunt\Model\CmsContentListRequest(); // \FlowHunt\Model\CmsContentListRequest

try {
    $result = $apiInstance->listCmsContent($domain_id, $workspace_id, $cms_content_list_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedCMSApi->listCmsContent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **cms_content_list_request** | [**\FlowHunt\Model\CmsContentListRequest**](../Model/CmsContentListRequest.md)|  | |

### Return type

[**\FlowHunt\Model\CmsContentPageResponse**](../Model/CmsContentPageResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listCmsPostTypes()`

```php
listCmsPostTypes($domain_id, $workspace_id): \FlowHunt\Model\CmsPostTypeResponse[]
```

List Cms Post Types

Return the content types the CMS stores.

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


$apiInstance = new FlowHunt\Api\AmICitedCMSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->listCmsPostTypes($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedCMSApi->listCmsPostTypes: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\CmsPostTypeResponse[]**](../Model/CmsPostTypeResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listCmsTaxonomyTerms()`

```php
listCmsTaxonomyTerms($domain_id, $workspace_id, $cms_taxonomy_terms_request): \FlowHunt\Model\CmsTaxonomyTermResponse[]
```

List Cms Taxonomy Terms

Return the terms of one taxonomy.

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


$apiInstance = new FlowHunt\Api\AmICitedCMSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$cms_taxonomy_terms_request = new \FlowHunt\Model\CmsTaxonomyTermsRequest(); // \FlowHunt\Model\CmsTaxonomyTermsRequest

try {
    $result = $apiInstance->listCmsTaxonomyTerms($domain_id, $workspace_id, $cms_taxonomy_terms_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedCMSApi->listCmsTaxonomyTerms: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **cms_taxonomy_terms_request** | [**\FlowHunt\Model\CmsTaxonomyTermsRequest**](../Model/CmsTaxonomyTermsRequest.md)|  | |

### Return type

[**\FlowHunt\Model\CmsTaxonomyTermResponse[]**](../Model/CmsTaxonomyTermResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `publishCmsContent()`

```php
publishCmsContent($domain_id, $external_id, $post_type, $workspace_id): \FlowHunt\Model\CmsWriteResponse
```

Publish Cms Content

Publish a draft that exists in the domain's CMS.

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


$apiInstance = new FlowHunt\Api\AmICitedCMSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$external_id = 'external_id_example'; // string
$post_type = 'post_type_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->publishCmsContent($domain_id, $external_id, $post_type, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedCMSApi->publishCmsContent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **external_id** | **string**|  | |
| **post_type** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\CmsWriteResponse**](../Model/CmsWriteResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setCmsSource()`

```php
setCmsSource($domain_id, $workspace_id, $cms_source_update_request): \FlowHunt\Model\CmsConnectionResponse
```

Set Cms Source

Choose, change or clear the domain's one CMS.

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


$apiInstance = new FlowHunt\Api\AmICitedCMSApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$cms_source_update_request = new \FlowHunt\Model\CmsSourceUpdateRequest(); // \FlowHunt\Model\CmsSourceUpdateRequest

try {
    $result = $apiInstance->setCmsSource($domain_id, $workspace_id, $cms_source_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedCMSApi->setCmsSource: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **cms_source_update_request** | [**\FlowHunt\Model\CmsSourceUpdateRequest**](../Model/CmsSourceUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\CmsConnectionResponse**](../Model/CmsConnectionResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
