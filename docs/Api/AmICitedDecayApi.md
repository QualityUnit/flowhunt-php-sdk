# FlowHunt\AmICitedDecayApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getDecayAttribution()**](AmICitedDecayApi.md#getDecayAttribution) | **GET** /v2/amicited/decay/attribution | Get Decay Attribution |


## `getDecayAttribution()`

```php
getDecayAttribution($workspace_id, $domain_id, $current_start, $current_end, $prior_start, $prior_end, $filter, $altitude, $direction, $min_impressions, $min_abs_delta_clicks, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\AmICitedDecayResponse
```

Get Decay Attribution

Split each row's click change into position, demand and click-through.  Every decomposed row's components sum exactly to its click delta, and the site totals sum exactly to the site's, with the new, lost and unattributed clicks reported as their own lines rather than absorbed. Expected click-through comes from this workspace's own fitted curve, one snapshot applied to both periods; a workspace with no fit gets demand against the total click-through change and is told so. Incomparable periods are refused with a 400 rather than answered.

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


$apiInstance = new FlowHunt\Api\AmICitedDecayApi(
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
$filter = array('filter_example'); // string[]
$altitude = new \FlowHunt\Model\\FlowHunt\Model\DecayAltitude(); // \FlowHunt\Model\DecayAltitude
$direction = new \FlowHunt\Model\\FlowHunt\Model\DecayDirection(); // \FlowHunt\Model\DecayDirection
$min_impressions = 100; // int
$min_abs_delta_clicks = 0; // int
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\DecaySort(); // \FlowHunt\Model\DecaySort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getDecayAttribution($workspace_id, $domain_id, $current_start, $current_end, $prior_start, $prior_end, $filter, $altitude, $direction, $min_impressions, $min_abs_delta_clicks, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedDecayApi->getDecayAttribution: ', $e->getMessage(), PHP_EOL;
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
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **altitude** | [**\FlowHunt\Model\DecayAltitude**](../Model/.md)|  | [optional] |
| **direction** | [**\FlowHunt\Model\DecayDirection**](../Model/.md)|  | [optional] |
| **min_impressions** | **int**|  | [optional] [default to 100] |
| **min_abs_delta_clicks** | **int**|  | [optional] [default to 0] |
| **sort_by** | [**\FlowHunt\Model\DecaySort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AmICitedDecayResponse**](../Model/AmICitedDecayResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
