# FlowHunt\AmICitedPlatformReportsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getPlatformReportPreviews()**](AmICitedPlatformReportsApi.md#getPlatformReportPreviews) | **GET** /v2/amicited/platform-report-previews | Get Platform Report Previews |


## `getPlatformReportPreviews()`

```php
getPlatformReportPreviews($start_date, $end_date, $workspace_id, $domain_id): \FlowHunt\Model\AmICitedPlatformPreviewsResponse
```

Get Platform Report Previews

Return card-specific aggregates from six concurrent warehouse jobs.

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


$apiInstance = new FlowHunt\Api\AmICitedPlatformReportsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->getPlatformReportPreviews($start_date, $end_date, $workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPlatformReportsApi->getPlatformReportPreviews: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AmICitedPlatformPreviewsResponse**](../Model/AmICitedPlatformPreviewsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
