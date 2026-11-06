# FlowHunt\AmICitedCampaignDiagnosticsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getCampaignDiagnostics()**](AmICitedCampaignDiagnosticsApi.md#getCampaignDiagnostics) | **GET** /v2/amicited/campaign-diagnostics | Get Campaign Diagnostics |


## `getCampaignDiagnostics()`

```php
getCampaignDiagnostics($workspace_id, $domain_id, $start_date, $end_date, $metric, $ad_platform, $target_cpa_micros): \FlowHunt\Model\AmICitedCampaignDiagnosticsResponse
```

Get Campaign Diagnostics

Return which campaigns to scale, keep testing or stop, with the evidence.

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


$apiInstance = new FlowHunt\Api\AmICitedCampaignDiagnosticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$metric = 'metric_example'; // string | Count shop orders attributed to the campaign, GA4 last-touch conversions of tracked visits (both comparable across platforms), or the platform's own reported conversions. Omitted: the first of these that has acquisitions in the window
$ad_platform = 'ad_platform_example'; // string | Limit the cohort to one platform. Platform conversions always use one platform; without this, the one that spent the most
$target_cpa_micros = 56; // int | Target cost per acquisition in reporting-currency micros; the cohort's average CPA when omitted

try {
    $result = $apiInstance->getCampaignDiagnostics($workspace_id, $domain_id, $start_date, $end_date, $metric, $ad_platform, $target_cpa_micros);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedCampaignDiagnosticsApi->getCampaignDiagnostics: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **metric** | **string**| Count shop orders attributed to the campaign, GA4 last-touch conversions of tracked visits (both comparable across platforms), or the platform&#39;s own reported conversions. Omitted: the first of these that has acquisitions in the window | [optional] |
| **ad_platform** | **string**| Limit the cohort to one platform. Platform conversions always use one platform; without this, the one that spent the most | [optional] |
| **target_cpa_micros** | **int**| Target cost per acquisition in reporting-currency micros; the cohort&#39;s average CPA when omitted | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedCampaignDiagnosticsResponse**](../Model/AmICitedCampaignDiagnosticsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
