# FlowHunt\AmICitedDesktopApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**reportDesktopUsage()**](AmICitedDesktopApi.md#reportDesktopUsage) | **POST** /v2/amicited/desktop/usage | Report Desktop Usage |


## `reportDesktopUsage()`

```php
reportDesktopUsage($desktop_usage_event_request): \FlowHunt\Model\DesktopUsageEventResponse
```

Report Desktop Usage

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\AmICitedDesktopApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$desktop_usage_event_request = new \FlowHunt\Model\DesktopUsageEventRequest(); // \FlowHunt\Model\DesktopUsageEventRequest

try {
    $result = $apiInstance->reportDesktopUsage($desktop_usage_event_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedDesktopApi->reportDesktopUsage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **desktop_usage_event_request** | [**\FlowHunt\Model\DesktopUsageEventRequest**](../Model/DesktopUsageEventRequest.md)|  | |

### Return type

[**\FlowHunt\Model\DesktopUsageEventResponse**](../Model/DesktopUsageEventResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
