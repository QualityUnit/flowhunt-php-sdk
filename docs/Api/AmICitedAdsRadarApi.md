# FlowHunt\AmICitedAdsRadarApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAdsRadar()**](AmICitedAdsRadarApi.md#getAdsRadar) | **GET** /v2/amicited/analytics/ad-radar | Get Ads Radar |


## `getAdsRadar()`

```php
getAdsRadar($workspace_id, $domain_id, $days, $start_date, $end_date, $provider, $country, $tag_id): \FlowHunt\Model\AmICitedAdsRadarResponse
```

Get Ads Radar

The Ads radar report: the sponsored placements AI answers carried for the domain's tracked prompts, as headline counts against the previous window, ads per day, and the most shown ads and advertisers.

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


$apiInstance = new FlowHunt\Api\AmICitedAdsRadarApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain to report on
$days = 30; // int | Window size ending today (UTC).
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of a custom range (UTC). With end_date, overrides days.
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of a custom range, inclusive (UTC).
$provider = 'provider_example'; // string | Restrict every figure to the answers of one AI engine (e.g. 'chatgpt'). Omit for all engines.
$country = 'country_example'; // string | Restrict results to a single tracking country (ISO alpha-2, e.g. 'US', 'DE'). Omit for all countries.
$tag_id = 'tag_id_example'; // string | Restrict results to prompts assigned to this tag. Omit for all tagged and untagged prompts.

try {
    $result = $apiInstance->getAdsRadar($workspace_id, $domain_id, $days, $start_date, $end_date, $provider, $country, $tag_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAdsRadarApi->getAdsRadar: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain to report on | |
| **days** | **int**| Window size ending today (UTC). | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day of a custom range (UTC). With end_date, overrides days. | [optional] |
| **end_date** | **\DateTime**| Last day of a custom range, inclusive (UTC). | [optional] |
| **provider** | **string**| Restrict every figure to the answers of one AI engine (e.g. &#39;chatgpt&#39;). Omit for all engines. | [optional] |
| **country** | **string**| Restrict results to a single tracking country (ISO alpha-2, e.g. &#39;US&#39;, &#39;DE&#39;). Omit for all countries. | [optional] |
| **tag_id** | **string**| Restrict results to prompts assigned to this tag. Omit for all tagged and untagged prompts. | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedAdsRadarResponse**](../Model/AmICitedAdsRadarResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
