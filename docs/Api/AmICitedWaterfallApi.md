# FlowHunt\AmICitedWaterfallApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getClickWaterfall()**](AmICitedWaterfallApi.md#getClickWaterfall) | **GET** /v2/amicited/waterfall/clicks | Get Click Waterfall |


## `getClickWaterfall()`

```php
getClickWaterfall($workspace_id, $domain_id, $current_start, $current_end, $prior_start, $prior_end, $altitude, $contributor_limit, $contributor_offset, $search, $filter, $intent, $organic_only): \FlowHunt\Model\AmICitedClickWaterfallResponse
```

Get Click Waterfall

Decompose the organic click change between two comparable periods.  Every query, page or directory is classified as new, improved, declined or lost, plus an explicit unattributed bucket carrying the clicks Search Console reports but will not name. The buckets sum exactly to the net change; incomparable periods are refused with a 400 rather than answered.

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


$apiInstance = new FlowHunt\Api\AmICitedWaterfallApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$current_start = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$current_end = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$prior_start = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$prior_end = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$altitude = new \FlowHunt\Model\\FlowHunt\Model\WaterfallAltitude(); // \FlowHunt\Model\WaterfallAltitude
$contributor_limit = 10; // int
$contributor_offset = 0; // int
$search = 'search_example'; // string
$filter = array('filter_example'); // string[]
$intent = 'intent_example'; // string
$organic_only = false; // bool | Count organic search clicks only, without paid search-term clicks

try {
    $result = $apiInstance->getClickWaterfall($workspace_id, $domain_id, $current_start, $current_end, $prior_start, $prior_end, $altitude, $contributor_limit, $contributor_offset, $search, $filter, $intent, $organic_only);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedWaterfallApi->getClickWaterfall: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **current_start** | **\DateTime**|  | |
| **current_end** | **\DateTime**|  | |
| **prior_start** | **\DateTime**|  | |
| **prior_end** | **\DateTime**|  | |
| **altitude** | [**\FlowHunt\Model\WaterfallAltitude**](../Model/.md)|  | [optional] |
| **contributor_limit** | **int**|  | [optional] [default to 10] |
| **contributor_offset** | **int**|  | [optional] [default to 0] |
| **search** | **string**|  | [optional] |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **intent** | **string**|  | [optional] |
| **organic_only** | **bool**| Count organic search clicks only, without paid search-term clicks | [optional] [default to false] |

### Return type

[**\FlowHunt\Model\AmICitedClickWaterfallResponse**](../Model/AmICitedClickWaterfallResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
