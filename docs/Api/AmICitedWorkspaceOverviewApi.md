# FlowHunt\AmICitedWorkspaceOverviewApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAmicitedWorkspaceOverview()**](AmICitedWorkspaceOverviewApi.md#getAmicitedWorkspaceOverview) | **GET** /v2/amicited/workspace-overview | Get Amicited Workspace Overview |


## `getAmicitedWorkspaceOverview()`

```php
getAmicitedWorkspaceOverview($workspace_id, $period): \FlowHunt\Model\AmICitedWorkspaceOverviewResponse
```

Get Amicited Workspace Overview

Return batched operational and analytics state for all workspace domains.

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


$apiInstance = new FlowHunt\Api\AmICitedWorkspaceOverviewApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$period = new \FlowHunt\Model\\FlowHunt\Model\WorkspaceOverviewPeriod(); // \FlowHunt\Model\WorkspaceOverviewPeriod

try {
    $result = $apiInstance->getAmicitedWorkspaceOverview($workspace_id, $period);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedWorkspaceOverviewApi->getAmicitedWorkspaceOverview: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **period** | [**\FlowHunt\Model\WorkspaceOverviewPeriod**](../Model/.md)|  | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedWorkspaceOverviewResponse**](../Model/AmICitedWorkspaceOverviewResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
