# FlowHunt\AmICitedAdminFingerprintsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createFingerprint()**](AmICitedAdminFingerprintsApi.md#createFingerprint) | **POST** /v2/amicited/admin/fingerprints | Create Fingerprint |
| [**deleteFingerprint()**](AmICitedAdminFingerprintsApi.md#deleteFingerprint) | **DELETE** /v2/amicited/admin/fingerprints/{fingerprint_id} | Delete Fingerprint |
| [**getHealthSummary()**](AmICitedAdminFingerprintsApi.md#getHealthSummary) | **GET** /v2/amicited/admin/fingerprints/health | Get Health Summary |
| [**listFingerprints()**](AmICitedAdminFingerprintsApi.md#listFingerprints) | **GET** /v2/amicited/admin/fingerprints | List Fingerprints |
| [**reactivateFingerprint()**](AmICitedAdminFingerprintsApi.md#reactivateFingerprint) | **POST** /v2/amicited/admin/fingerprints/{fingerprint_id}/reactivate | Reactivate Fingerprint |


## `createFingerprint()`

```php
createFingerprint($workspace_id, $am_i_cited_fingerprint_create_request): \FlowHunt\Model\AmICitedFingerprintResponse
```

Create Fingerprint

Manually add a new fingerprint.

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


$apiInstance = new FlowHunt\Api\AmICitedAdminFingerprintsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_fingerprint_create_request = new \FlowHunt\Model\AmICitedFingerprintCreateRequest(); // \FlowHunt\Model\AmICitedFingerprintCreateRequest

try {
    $result = $apiInstance->createFingerprint($workspace_id, $am_i_cited_fingerprint_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAdminFingerprintsApi->createFingerprint: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_fingerprint_create_request** | [**\FlowHunt\Model\AmICitedFingerprintCreateRequest**](../Model/AmICitedFingerprintCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedFingerprintResponse**](../Model/AmICitedFingerprintResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteFingerprint()`

```php
deleteFingerprint($fingerprint_id, $workspace_id)
```

Delete Fingerprint

Remove a fingerprint.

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


$apiInstance = new FlowHunt\Api\AmICitedAdminFingerprintsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$fingerprint_id = 'fingerprint_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $apiInstance->deleteFingerprint($fingerprint_id, $workspace_id);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAdminFingerprintsApi->deleteFingerprint: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **fingerprint_id** | **string**|  | |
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

## `getHealthSummary()`

```php
getHealthSummary($workspace_id, $provider): \FlowHunt\Model\AmICitedFingerprintHealthSummaryResponse
```

Get Health Summary

Return summary dashboard stats for fingerprints.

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


$apiInstance = new FlowHunt\Api\AmICitedAdminFingerprintsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$provider = 'provider_example'; // string | Filter by provider

try {
    $result = $apiInstance->getHealthSummary($workspace_id, $provider);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAdminFingerprintsApi->getHealthSummary: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **provider** | **string**| Filter by provider | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedFingerprintHealthSummaryResponse**](../Model/AmICitedFingerprintHealthSummaryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listFingerprints()`

```php
listFingerprints($workspace_id, $provider): \FlowHunt\Model\AmICitedFingerprintListResponse
```

List Fingerprints

List all fingerprints with their health metrics.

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


$apiInstance = new FlowHunt\Api\AmICitedAdminFingerprintsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$provider = 'provider_example'; // string | Filter by provider

try {
    $result = $apiInstance->listFingerprints($workspace_id, $provider);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAdminFingerprintsApi->listFingerprints: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **provider** | **string**| Filter by provider | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedFingerprintListResponse**](../Model/AmICitedFingerprintListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `reactivateFingerprint()`

```php
reactivateFingerprint($fingerprint_id, $workspace_id): \FlowHunt\Model\AmICitedFingerprintResponse
```

Reactivate Fingerprint

Manually reactivate an expired fingerprint.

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


$apiInstance = new FlowHunt\Api\AmICitedAdminFingerprintsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$fingerprint_id = 'fingerprint_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->reactivateFingerprint($fingerprint_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAdminFingerprintsApi->reactivateFingerprint: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **fingerprint_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\AmICitedFingerprintResponse**](../Model/AmICitedFingerprintResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
