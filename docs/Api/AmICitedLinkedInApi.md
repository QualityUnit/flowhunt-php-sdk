# FlowHunt\AmICitedLinkedInApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAudience()**](AmICitedLinkedInApi.md#getAudience) | **GET** /v2/amicited/linkedin-platform/audience | Get Audience |
| [**getBudgets()**](AmICitedLinkedInApi.md#getBudgets) | **GET** /v2/amicited/linkedin-platform/budgets | Get Budgets |
| [**getCampaignGroups()**](AmICitedLinkedInApi.md#getCampaignGroups) | **GET** /v2/amicited/linkedin-platform/campaign-groups | Get Campaign Groups |
| [**getCompanies()**](AmICitedLinkedInApi.md#getCompanies) | **GET** /v2/amicited/linkedin-platform/companies | Get Companies |
| [**getConversions()**](AmICitedLinkedInApi.md#getConversions) | **GET** /v2/amicited/linkedin-platform/conversions | Get Conversions |
| [**getCostTrends()**](AmICitedLinkedInApi.md#getCostTrends) | **GET** /v2/amicited/linkedin-platform/cost-trends | Get Cost Trends |
| [**getCreatives()**](AmICitedLinkedInApi.md#getCreatives) | **GET** /v2/amicited/linkedin-platform/creatives | Get Creatives |
| [**getFrequency()**](AmICitedLinkedInApi.md#getFrequency) | **GET** /v2/amicited/linkedin-platform/frequency | Get Frequency |
| [**getLinkedinCampaigns()**](AmICitedLinkedInApi.md#getLinkedinCampaigns) | **GET** /v2/amicited/linkedin-platform/campaigns | Get Linkedin Campaigns |
| [**getLinkedinPerformance()**](AmICitedLinkedInApi.md#getLinkedinPerformance) | **GET** /v2/amicited/linkedin-platform/performance | Get Linkedin Performance |
| [**getMovers()**](AmICitedLinkedInApi.md#getMovers) | **GET** /v2/amicited/linkedin-platform/movers | Get Movers |
| [**getPacing()**](AmICitedLinkedInApi.md#getPacing) | **GET** /v2/amicited/linkedin-platform/pacing | Get Pacing |
| [**getRestatement()**](AmICitedLinkedInApi.md#getRestatement) | **GET** /v2/amicited/linkedin-platform/restatement | Get Restatement |
| [**getWeekday()**](AmICitedLinkedInApi.md#getWeekday) | **GET** /v2/amicited/linkedin-platform/weekday | Get Weekday |


## `getAudience()`

```php
getAudience($workspace_id, $domain_id, $start_date, $end_date, $pivot, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\LinkedInAudienceResponse
```

Get Audience

Return LinkedIn audience segments for the selected pivot.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkedInApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$pivot = 'pivot_example'; // string
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$campaign_id = 'campaign_id_example'; // string

try {
    $result = $apiInstance->getAudience($workspace_id, $domain_id, $start_date, $end_date, $pivot, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkedInApi->getAudience: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **pivot** | **string**|  | |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **campaign_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\LinkedInAudienceResponse**](../Model/LinkedInAudienceResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBudgets()`

```php
getBudgets($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\LinkedInBudgetsResponse
```

Get Budgets

Return LinkedIn campaign and campaign-group budget health.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkedInApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$campaign_id = 'campaign_id_example'; // string

try {
    $result = $apiInstance->getBudgets($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkedInApi->getBudgets: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **campaign_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\LinkedInBudgetsResponse**](../Model/LinkedInBudgetsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCampaignGroups()`

```php
getCampaignGroups($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\LinkedInCampaignGroupsResponse
```

Get Campaign Groups

Return LinkedIn campaign groups ranked by spend.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkedInApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$campaign_id = 'campaign_id_example'; // string

try {
    $result = $apiInstance->getCampaignGroups($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkedInApi->getCampaignGroups: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **campaign_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\LinkedInCampaignGroupsResponse**](../Model/LinkedInCampaignGroupsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCompanies()`

```php
getCompanies($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\LinkedInCompaniesResponse
```

Get Companies

Return LinkedIn company engagement.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkedInApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$campaign_id = 'campaign_id_example'; // string

try {
    $result = $apiInstance->getCompanies($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkedInApi->getCompanies: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **campaign_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\LinkedInCompaniesResponse**](../Model/LinkedInCompaniesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getConversions()`

```php
getConversions($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\LinkedInConversionsResponse
```

Get Conversions

Return LinkedIn platform-reported conversion efficiency.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkedInApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$campaign_id = 'campaign_id_example'; // string

try {
    $result = $apiInstance->getConversions($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkedInApi->getConversions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **campaign_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\LinkedInConversionsResponse**](../Model/LinkedInConversionsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCostTrends()`

```php
getCostTrends($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\LinkedInCostTrendsResponse
```

Get Cost Trends

Return monthly LinkedIn delivery costs and exchange-rate effects.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkedInApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$campaign_id = 'campaign_id_example'; // string

try {
    $result = $apiInstance->getCostTrends($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkedInApi->getCostTrends: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **campaign_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\LinkedInCostTrendsResponse**](../Model/LinkedInCostTrendsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCreatives()`

```php
getCreatives($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\LinkedInCreativesResponse
```

Get Creatives

Return LinkedIn creatives with fatigue signals.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkedInApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$campaign_id = 'campaign_id_example'; // string

try {
    $result = $apiInstance->getCreatives($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkedInApi->getCreatives: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **campaign_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\LinkedInCreativesResponse**](../Model/LinkedInCreativesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getFrequency()`

```php
getFrequency($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id, $window_days): \FlowHunt\Model\LinkedInFrequencyResponse
```

Get Frequency

Return rolling LinkedIn reach frequency and audience penetration.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkedInApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$campaign_id = 'campaign_id_example'; // string
$window_days = 30; // int

try {
    $result = $apiInstance->getFrequency($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id, $window_days);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkedInApi->getFrequency: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **campaign_id** | **string**|  | [optional] |
| **window_days** | **int**|  | [optional] [default to 30] |

### Return type

[**\FlowHunt\Model\LinkedInFrequencyResponse**](../Model/LinkedInFrequencyResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getLinkedinCampaigns()`

```php
getLinkedinCampaigns($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\LinkedInCampaignsResponse
```

Get Linkedin Campaigns

Return LinkedIn campaigns ranked by spend.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkedInApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$campaign_id = 'campaign_id_example'; // string

try {
    $result = $apiInstance->getLinkedinCampaigns($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkedInApi->getLinkedinCampaigns: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **campaign_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\LinkedInCampaignsResponse**](../Model/LinkedInCampaignsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getLinkedinPerformance()`

```php
getLinkedinPerformance($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\LinkedInPerformanceResponse
```

Get Linkedin Performance

Return LinkedIn Ads spend and delivery day by day.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkedInApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$campaign_id = 'campaign_id_example'; // string

try {
    $result = $apiInstance->getLinkedinPerformance($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkedInApi->getLinkedinPerformance: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **campaign_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\LinkedInPerformanceResponse**](../Model/LinkedInPerformanceResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getMovers()`

```php
getMovers($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\LinkedInMoversResponse
```

Get Movers

Return campaign-group movement against the previous window.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkedInApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$campaign_id = 'campaign_id_example'; // string

try {
    $result = $apiInstance->getMovers($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkedInApi->getMovers: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **campaign_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\LinkedInMoversResponse**](../Model/LinkedInMoversResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPacing()`

```php
getPacing($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\LinkedInPacingResponse
```

Get Pacing

Return monthly LinkedIn delivery pace and current-month projection.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkedInApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$campaign_id = 'campaign_id_example'; // string

try {
    $result = $apiInstance->getPacing($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkedInApi->getPacing: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **campaign_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\LinkedInPacingResponse**](../Model/LinkedInPacingResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getRestatement()`

```php
getRestatement($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\LinkedInRestatementResponse
```

Get Restatement

Return LinkedIn conversion restatement maturity.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkedInApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$campaign_id = 'campaign_id_example'; // string

try {
    $result = $apiInstance->getRestatement($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkedInApi->getRestatement: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **campaign_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\LinkedInRestatementResponse**](../Model/LinkedInRestatementResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getWeekday()`

```php
getWeekday($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\LinkedInWeekdayResponse
```

Get Weekday

Return LinkedIn delivery and conversions by ISO weekday.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkedInApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$campaign_id = 'campaign_id_example'; // string

try {
    $result = $apiInstance->getWeekday($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkedInApi->getWeekday: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |
| **campaign_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\LinkedInWeekdayResponse**](../Model/LinkedInWeekdayResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
