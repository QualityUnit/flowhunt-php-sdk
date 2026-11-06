# FlowHunt\AmICitedMetaApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAdsetEfficiency()**](AmICitedMetaApi.md#getAdsetEfficiency) | **GET** /v2/amicited/meta-platform/audience-efficiency | Get Adset Efficiency |
| [**getAttributionReality()**](AmICitedMetaApi.md#getAttributionReality) | **GET** /v2/amicited/meta-platform/attribution-reality | Get Attribution Reality |
| [**getDayparting()**](AmICitedMetaApi.md#getDayparting) | **GET** /v2/amicited/meta-platform/dayparting | Get Dayparting |
| [**getMetaCampaigns()**](AmICitedMetaApi.md#getMetaCampaigns) | **GET** /v2/amicited/meta-platform/campaigns | Get Meta Campaigns |
| [**getMetaPerformance()**](AmICitedMetaApi.md#getMetaPerformance) | **GET** /v2/amicited/meta-platform/performance | Get Meta Performance |
| [**getMetaScaling()**](AmICitedMetaApi.md#getMetaScaling) | **GET** /v2/amicited/meta-platform/scaling | Get Meta Scaling |
| [**getNewCustomerCac()**](AmICitedMetaApi.md#getNewCustomerCac) | **GET** /v2/amicited/meta-platform/new-customer-cac | Get New Customer Cac |
| [**getProfitTrueRoas()**](AmICitedMetaApi.md#getProfitTrueRoas) | **GET** /v2/amicited/meta-platform/profit-true-roas | Get Profit True Roas |
| [**getSaturation()**](AmICitedMetaApi.md#getSaturation) | **GET** /v2/amicited/meta-platform/saturation | Get Saturation |


## `getAdsetEfficiency()`

```php
getAdsetEfficiency($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id, $adset_id): \FlowHunt\Model\AdsetEfficiencyResponse
```

Get Adset Efficiency

Return ad-set delivery metrics with shop-realized order efficiency.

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


$apiInstance = new FlowHunt\Api\AmICitedMetaApi(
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
$adset_id = 'adset_id_example'; // string

try {
    $result = $apiInstance->getAdsetEfficiency($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id, $adset_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedMetaApi->getAdsetEfficiency: ', $e->getMessage(), PHP_EOL;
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
| **adset_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\AdsetEfficiencyResponse**](../Model/AdsetEfficiencyResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAttributionReality()`

```php
getAttributionReality($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\AttributionRealityResponse
```

Get Attribution Reality

Return daily Meta claims alongside realized shop orders and revenue.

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


$apiInstance = new FlowHunt\Api\AmICitedMetaApi(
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
    $result = $apiInstance->getAttributionReality($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedMetaApi->getAttributionReality: ', $e->getMessage(), PHP_EOL;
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

[**\FlowHunt\Model\AttributionRealityResponse**](../Model/AttributionRealityResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getDayparting()`

```php
getDayparting($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\DaypartingResponse
```

Get Dayparting

Return hourly Meta spend share beside realized shop order share.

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


$apiInstance = new FlowHunt\Api\AmICitedMetaApi(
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
    $result = $apiInstance->getDayparting($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedMetaApi->getDayparting: ', $e->getMessage(), PHP_EOL;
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

[**\FlowHunt\Model\DaypartingResponse**](../Model/DaypartingResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getMetaCampaigns()`

```php
getMetaCampaigns($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\MetaCampaignsResponse
```

Get Meta Campaigns

Return Meta campaigns ranked by selected-window spend.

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


$apiInstance = new FlowHunt\Api\AmICitedMetaApi(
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
    $result = $apiInstance->getMetaCampaigns($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedMetaApi->getMetaCampaigns: ', $e->getMessage(), PHP_EOL;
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

[**\FlowHunt\Model\MetaCampaignsResponse**](../Model/MetaCampaignsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getMetaPerformance()`

```php
getMetaPerformance($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\MetaPerformanceResponse
```

Get Meta Performance

Return Meta platform spend and delivery day by day.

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


$apiInstance = new FlowHunt\Api\AmICitedMetaApi(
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
    $result = $apiInstance->getMetaPerformance($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedMetaApi->getMetaPerformance: ', $e->getMessage(), PHP_EOL;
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

[**\FlowHunt\Model\MetaPerformanceResponse**](../Model/MetaPerformanceResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getMetaScaling()`

```php
getMetaScaling($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\AmICitedMetaScalingResponse
```

Get Meta Scaling

Return spend tiers, marginal cost, scale steps and mature customer value.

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


$apiInstance = new FlowHunt\Api\AmICitedMetaApi(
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
    $result = $apiInstance->getMetaScaling($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedMetaApi->getMetaScaling: ', $e->getMessage(), PHP_EOL;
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

[**\FlowHunt\Model\AmICitedMetaScalingResponse**](../Model/AmICitedMetaScalingResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getNewCustomerCac()`

```php
getNewCustomerCac($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\NewCustomerCacResponse
```

Get New Customer Cac

Return Meta spend per customer first seen by the shop.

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


$apiInstance = new FlowHunt\Api\AmICitedMetaApi(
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
    $result = $apiInstance->getNewCustomerCac($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedMetaApi->getNewCustomerCac: ', $e->getMessage(), PHP_EOL;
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

[**\FlowHunt\Model\NewCustomerCacResponse**](../Model/NewCustomerCacResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getProfitTrueRoas()`

```php
getProfitTrueRoas($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\ProfitTrueRoasResponse
```

Get Profit True Roas

Return daily spend returns against shop revenue and contribution margins.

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


$apiInstance = new FlowHunt\Api\AmICitedMetaApi(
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
    $result = $apiInstance->getProfitTrueRoas($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedMetaApi->getProfitTrueRoas: ', $e->getMessage(), PHP_EOL;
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

[**\FlowHunt\Model\ProfitTrueRoasResponse**](../Model/ProfitTrueRoasResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSaturation()`

```php
getSaturation($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id): \FlowHunt\Model\SaturationResponse
```

Get Saturation

Return daily reach, click, and frequency signals for saturation analysis.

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


$apiInstance = new FlowHunt\Api\AmICitedMetaApi(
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
    $result = $apiInstance->getSaturation($workspace_id, $domain_id, $start_date, $end_date, $comparison_start_date, $comparison_end_date, $campaign_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedMetaApi->getSaturation: ', $e->getMessage(), PHP_EOL;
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

[**\FlowHunt\Model\SaturationResponse**](../Model/SaturationResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
