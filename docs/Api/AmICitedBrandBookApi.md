# FlowHunt\AmICitedBrandBookApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createBrandBookSection()**](AmICitedBrandBookApi.md#createBrandBookSection) | **POST** /v2/amicited/brand-book/sections | Create Brand Book Section |
| [**deleteBrandBookSection()**](AmICitedBrandBookApi.md#deleteBrandBookSection) | **DELETE** /v2/amicited/brand-book/sections/{section_id} | Delete Brand Book Section |
| [**getBrandBook()**](AmICitedBrandBookApi.md#getBrandBook) | **GET** /v2/amicited/brand-book | Get Brand Book |
| [**getBrandBookSection()**](AmICitedBrandBookApi.md#getBrandBookSection) | **GET** /v2/amicited/brand-book/sections/{section_id} | Get Brand Book Section |
| [**getBrandBookSectionVersion()**](AmICitedBrandBookApi.md#getBrandBookSectionVersion) | **GET** /v2/amicited/brand-book/sections/{section_id}/versions/{version_id} | Get Brand Book Section Version |
| [**getBrandBookSkill()**](AmICitedBrandBookApi.md#getBrandBookSkill) | **GET** /v2/amicited/brand-book/skill | Get Brand Book Skill |
| [**listBrandBookSectionVersions()**](AmICitedBrandBookApi.md#listBrandBookSectionVersions) | **GET** /v2/amicited/brand-book/sections/{section_id}/versions | List Brand Book Section Versions |
| [**restoreBrandBookSectionVersion()**](AmICitedBrandBookApi.md#restoreBrandBookSectionVersion) | **POST** /v2/amicited/brand-book/sections/{section_id}/versions/{version_id}/restore | Restore Brand Book Section Version |
| [**saveBrandBookSource()**](AmICitedBrandBookApi.md#saveBrandBookSource) | **POST** /v2/amicited/brand-book/source | Save Brand Book Source |
| [**updateBrandBookSection()**](AmICitedBrandBookApi.md#updateBrandBookSection) | **PATCH** /v2/amicited/brand-book/sections/{section_id} | Update Brand Book Section |


## `createBrandBookSection()`

```php
createBrandBookSection($workspace_id, $brand_book_section_create_request): \FlowHunt\Model\BrandBookSection
```

Create Brand Book Section

Create a Brand Book section.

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


$apiInstance = new FlowHunt\Api\AmICitedBrandBookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$brand_book_section_create_request = new \FlowHunt\Model\BrandBookSectionCreateRequest(); // \FlowHunt\Model\BrandBookSectionCreateRequest

try {
    $result = $apiInstance->createBrandBookSection($workspace_id, $brand_book_section_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBrandBookApi->createBrandBookSection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **brand_book_section_create_request** | [**\FlowHunt\Model\BrandBookSectionCreateRequest**](../Model/BrandBookSectionCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\BrandBookSection**](../Model/BrandBookSection.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteBrandBookSection()`

```php
deleteBrandBookSection($section_id, $domain_id, $workspace_id)
```

Delete Brand Book Section

Delete a Brand Book section.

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


$apiInstance = new FlowHunt\Api\AmICitedBrandBookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$section_id = 'section_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $apiInstance->deleteBrandBookSection($section_id, $domain_id, $workspace_id);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBrandBookApi->deleteBrandBookSection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **section_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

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

## `getBrandBook()`

```php
getBrandBook($domain_id, $workspace_id): \FlowHunt\Model\BrandBookResponse
```

Get Brand Book

Return a domain's Brand Book sections and completeness.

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


$apiInstance = new FlowHunt\Api\AmICitedBrandBookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getBrandBook($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBrandBookApi->getBrandBook: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\BrandBookResponse**](../Model/BrandBookResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBrandBookSection()`

```php
getBrandBookSection($section_id, $domain_id, $workspace_id): \FlowHunt\Model\BrandBookSection
```

Get Brand Book Section

Get one Brand Book section.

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


$apiInstance = new FlowHunt\Api\AmICitedBrandBookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$section_id = 'section_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getBrandBookSection($section_id, $domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBrandBookApi->getBrandBookSection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **section_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\BrandBookSection**](../Model/BrandBookSection.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBrandBookSectionVersion()`

```php
getBrandBookSectionVersion($section_id, $version_id, $domain_id, $workspace_id): \FlowHunt\Model\BrandBookSectionVersion
```

Get Brand Book Section Version

Get one saved version of a Brand Book section.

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


$apiInstance = new FlowHunt\Api\AmICitedBrandBookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$section_id = 'section_id_example'; // string
$version_id = 'version_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getBrandBookSectionVersion($section_id, $version_id, $domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBrandBookApi->getBrandBookSectionVersion: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **section_id** | **string**|  | |
| **version_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\BrandBookSectionVersion**](../Model/BrandBookSectionVersion.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBrandBookSkill()`

```php
getBrandBookSkill($domain_id, $workspace_id): \FlowHunt\Model\BrandBookSkillResponse
```

Get Brand Book Skill

Return the rendered skill text agents read for this domain.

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


$apiInstance = new FlowHunt\Api\AmICitedBrandBookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getBrandBookSkill($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBrandBookApi->getBrandBookSkill: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\BrandBookSkillResponse**](../Model/BrandBookSkillResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listBrandBookSectionVersions()`

```php
listBrandBookSectionVersions($section_id, $domain_id, $workspace_id): \FlowHunt\Model\BrandBookVersionsResponse
```

List Brand Book Section Versions

List the saved versions of a Brand Book section, newest first.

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


$apiInstance = new FlowHunt\Api\AmICitedBrandBookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$section_id = 'section_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->listBrandBookSectionVersions($section_id, $domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBrandBookApi->listBrandBookSectionVersions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **section_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\BrandBookVersionsResponse**](../Model/BrandBookVersionsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `restoreBrandBookSectionVersion()`

```php
restoreBrandBookSectionVersion($section_id, $version_id, $domain_id, $workspace_id): \FlowHunt\Model\BrandBookSection
```

Restore Brand Book Section Version

Make an older version the section's title, description and body again.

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


$apiInstance = new FlowHunt\Api\AmICitedBrandBookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$section_id = 'section_id_example'; // string
$version_id = 'version_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->restoreBrandBookSectionVersion($section_id, $version_id, $domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBrandBookApi->restoreBrandBookSectionVersion: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **section_id** | **string**|  | |
| **version_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\BrandBookSection**](../Model/BrandBookSection.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `saveBrandBookSource()`

```php
saveBrandBookSource($workspace_id, $domain_id, $file, $text): \FlowHunt\Model\BrandBookSourceResponse
```

Save Brand Book Source

Save the brand's own material as the domain's `brand-source` section.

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


$apiInstance = new FlowHunt\Api\AmICitedBrandBookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$file = '/path/to/file.txt'; // \SplFileObject
$text = 'text_example'; // string

try {
    $result = $apiInstance->saveBrandBookSource($workspace_id, $domain_id, $file, $text);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBrandBookApi->saveBrandBookSource: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **file** | **\SplFileObject****\SplFileObject**|  | [optional] |
| **text** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\BrandBookSourceResponse**](../Model/BrandBookSourceResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateBrandBookSection()`

```php
updateBrandBookSection($section_id, $domain_id, $workspace_id, $brand_book_section_update_request): \FlowHunt\Model\BrandBookSection
```

Update Brand Book Section

Update the supplied fields of a Brand Book section.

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


$apiInstance = new FlowHunt\Api\AmICitedBrandBookApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$section_id = 'section_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$brand_book_section_update_request = new \FlowHunt\Model\BrandBookSectionUpdateRequest(); // \FlowHunt\Model\BrandBookSectionUpdateRequest

try {
    $result = $apiInstance->updateBrandBookSection($section_id, $domain_id, $workspace_id, $brand_book_section_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedBrandBookApi->updateBrandBookSection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **section_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **brand_book_section_update_request** | [**\FlowHunt\Model\BrandBookSectionUpdateRequest**](../Model/BrandBookSectionUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\BrandBookSection**](../Model/BrandBookSection.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
