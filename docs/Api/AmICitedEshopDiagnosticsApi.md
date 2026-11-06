# FlowHunt\AmICitedEshopDiagnosticsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getEshopDataHealth()**](AmICitedEshopDiagnosticsApi.md#getEshopDataHealth) | **GET** /v2/amicited/eshop-diagnostics/data-health | Get Eshop Data Health |
| [**recheckEshopDataHealth()**](AmICitedEshopDiagnosticsApi.md#recheckEshopDataHealth) | **POST** /v2/amicited/eshop-diagnostics/data-health/recheck | Recheck Eshop Data Health |


## `getEshopDataHealth()`

```php
getEshopDataHealth($workspace_id, $domain_id, $start_date, $end_date): \FlowHunt\Model\AmICitedWebDataHealthResponse
```

Get Eshop Data Health

Return latest daily checks through shared report authorization.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopDiagnosticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive

try {
    $result = $apiInstance->getEshopDataHealth($workspace_id, $domain_id, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopDiagnosticsApi->getEshopDataHealth: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |

### Return type

[**\FlowHunt\Model\AmICitedWebDataHealthResponse**](../Model/AmICitedWebDataHealthResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `recheckEshopDataHealth()`

```php
recheckEshopDataHealth($am_i_cited_data_health_recheck_request): \FlowHunt\Model\AmICitedDataHealthRecheckResponse
```

Recheck Eshop Data Health

Queue stale or missing daily checks through shared authorization.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopDiagnosticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$am_i_cited_data_health_recheck_request = new \FlowHunt\Model\AmICitedDataHealthRecheckRequest(); // \FlowHunt\Model\AmICitedDataHealthRecheckRequest

try {
    $result = $apiInstance->recheckEshopDataHealth($am_i_cited_data_health_recheck_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopDiagnosticsApi->recheckEshopDataHealth: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **am_i_cited_data_health_recheck_request** | [**\FlowHunt\Model\AmICitedDataHealthRecheckRequest**](../Model/AmICitedDataHealthRecheckRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedDataHealthRecheckResponse**](../Model/AmICitedDataHealthRecheckResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
