# FlowHunt\AmICitedLocalResultsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**submitAmicitedLocalResults()**](AmICitedLocalResultsApi.md#submitAmicitedLocalResults) | **POST** /v2/amicited/local-results | Submit Amicited Local Results |


## `submitAmicitedLocalResults()`

```php
submitAmicitedLocalResults($workspace_id, $am_i_cited_local_results_submit_request): \FlowHunt\Model\AmICitedLocalResultsSubmitResponse
```

Submit Amicited Local Results

Upload a batch of locally checked AI answers for one domain.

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


$apiInstance = new FlowHunt\Api\AmICitedLocalResultsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_local_results_submit_request = new \FlowHunt\Model\AmICitedLocalResultsSubmitRequest(); // \FlowHunt\Model\AmICitedLocalResultsSubmitRequest

try {
    $result = $apiInstance->submitAmicitedLocalResults($workspace_id, $am_i_cited_local_results_submit_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLocalResultsApi->submitAmicitedLocalResults: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **am_i_cited_local_results_submit_request** | [**\FlowHunt\Model\AmICitedLocalResultsSubmitRequest**](../Model/AmICitedLocalResultsSubmitRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedLocalResultsSubmitResponse**](../Model/AmICitedLocalResultsSubmitResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
