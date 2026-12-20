# FlowHunt\AmICitedDashboardUsageApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**reportDashboardUsage()**](AmICitedDashboardUsageApi.md#reportDashboardUsage) | **POST** /v2/amicited/dashboard/usage | Report Dashboard Usage |


## `reportDashboardUsage()`

```php
reportDashboardUsage($workspace_id, $dashboard_usage_request): \FlowHunt\Model\DashboardUsageResponse
```

Report Dashboard Usage

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\AmICitedDashboardUsageApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$dashboard_usage_request = new \FlowHunt\Model\DashboardUsageRequest(); // \FlowHunt\Model\DashboardUsageRequest

try {
    $result = $apiInstance->reportDashboardUsage($workspace_id, $dashboard_usage_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedDashboardUsageApi->reportDashboardUsage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **dashboard_usage_request** | [**\FlowHunt\Model\DashboardUsageRequest**](../Model/DashboardUsageRequest.md)|  | |

### Return type

[**\FlowHunt\Model\DashboardUsageResponse**](../Model/DashboardUsageResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
