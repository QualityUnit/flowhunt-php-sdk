# FlowHunt\AmICitedEshopSettingsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**clearMarketingChannelDays()**](AmICitedEshopSettingsApi.md#clearMarketingChannelDays) | **DELETE** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days | Clear Marketing Channel Days |
| [**deleteEshopCostInputs()**](AmICitedEshopSettingsApi.md#deleteEshopCostInputs) | **DELETE** /v2/amicited/eshop-settings/cost-inputs/{effective_from} | Delete Eshop Cost Inputs |
| [**deleteEshopCustomCost()**](AmICitedEshopSettingsApi.md#deleteEshopCustomCost) | **DELETE** /v2/amicited/eshop-settings/custom-costs/{cost_id} | Delete Eshop Custom Cost |
| [**deleteEshopProductCost()**](AmICitedEshopSettingsApi.md#deleteEshopProductCost) | **DELETE** /v2/amicited/eshop-settings/product-costs/{effective_from} | Delete Eshop Product Cost |
| [**deleteEshopProfitPlan()**](AmICitedEshopSettingsApi.md#deleteEshopProfitPlan) | **DELETE** /v2/amicited/eshop-settings/profit-plans/{period_start} | Delete Eshop Profit Plan |
| [**deleteMarketingChannel()**](AmICitedEshopSettingsApi.md#deleteMarketingChannel) | **DELETE** /v2/amicited/eshop-settings/marketing-channels/{channel_id} | Delete Marketing Channel |
| [**exportEshopCustomCosts()**](AmICitedEshopSettingsApi.md#exportEshopCustomCosts) | **GET** /v2/amicited/eshop-settings/custom-costs/export | Export Eshop Custom Costs |
| [**exportEshopProductCosts()**](AmICitedEshopSettingsApi.md#exportEshopProductCosts) | **GET** /v2/amicited/eshop-settings/product-costs/export | Export Eshop Product Costs |
| [**exportMarketingChannelDays()**](AmICitedEshopSettingsApi.md#exportMarketingChannelDays) | **GET** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days/export | Export Marketing Channel Days |
| [**getCurrentEshopProfitPlan()**](AmICitedEshopSettingsApi.md#getCurrentEshopProfitPlan) | **GET** /v2/amicited/eshop-settings/profit-plans/current | Get Current Eshop Profit Plan |
| [**getEshopSettings()**](AmICitedEshopSettingsApi.md#getEshopSettings) | **GET** /v2/amicited/eshop-settings | Get Eshop Settings |
| [**importEshopCustomCosts()**](AmICitedEshopSettingsApi.md#importEshopCustomCosts) | **POST** /v2/amicited/eshop-settings/custom-costs/import | Import Eshop Custom Costs |
| [**importEshopProductCosts()**](AmICitedEshopSettingsApi.md#importEshopProductCosts) | **POST** /v2/amicited/eshop-settings/product-costs/import | Import Eshop Product Costs |
| [**importMarketingChannelDays()**](AmICitedEshopSettingsApi.md#importMarketingChannelDays) | **POST** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days/import | Import Marketing Channel Days |
| [**importMarketingChannels()**](AmICitedEshopSettingsApi.md#importMarketingChannels) | **POST** /v2/amicited/eshop-settings/marketing-channels/import | Import Marketing Channels |
| [**listEshopCostInputs()**](AmICitedEshopSettingsApi.md#listEshopCostInputs) | **GET** /v2/amicited/eshop-settings/cost-inputs | List Eshop Cost Inputs |
| [**listEshopCostsInForce()**](AmICitedEshopSettingsApi.md#listEshopCostsInForce) | **GET** /v2/amicited/eshop-settings/product-costs/current | List Eshop Costs In Force |
| [**listEshopCostsOverlapping()**](AmICitedEshopSettingsApi.md#listEshopCostsOverlapping) | **GET** /v2/amicited/eshop-settings/product-costs/history | List Eshop Costs Overlapping |
| [**listEshopCurrencies()**](AmICitedEshopSettingsApi.md#listEshopCurrencies) | **GET** /v2/amicited/eshop-settings/currencies | List Eshop Currencies |
| [**listEshopCustomCosts()**](AmICitedEshopSettingsApi.md#listEshopCustomCosts) | **GET** /v2/amicited/eshop-settings/custom-costs | List Eshop Custom Costs |
| [**listEshopPaymentMap()**](AmICitedEshopSettingsApi.md#listEshopPaymentMap) | **GET** /v2/amicited/eshop-settings/payment-map | List Eshop Payment Map |
| [**listEshopProductCosts()**](AmICitedEshopSettingsApi.md#listEshopProductCosts) | **GET** /v2/amicited/eshop-settings/product-costs | List Eshop Product Costs |
| [**listEshopProfitPlans()**](AmICitedEshopSettingsApi.md#listEshopProfitPlans) | **GET** /v2/amicited/eshop-settings/profit-plans | List Eshop Profit Plans |
| [**listEshopStatusMap()**](AmICitedEshopSettingsApi.md#listEshopStatusMap) | **GET** /v2/amicited/eshop-settings/status-map | List Eshop Status Map |
| [**listMarketingChannelDays()**](AmICitedEshopSettingsApi.md#listMarketingChannelDays) | **GET** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days | List Marketing Channel Days |
| [**listMarketingChannels()**](AmICitedEshopSettingsApi.md#listMarketingChannels) | **GET** /v2/amicited/eshop-settings/marketing-channels | List Marketing Channels |
| [**setEshopCustomerIdentity()**](AmICitedEshopSettingsApi.md#setEshopCustomerIdentity) | **PUT** /v2/amicited/eshop-settings/customer-identity | Set Eshop Customer Identity |
| [**setEshopProductCost()**](AmICitedEshopSettingsApi.md#setEshopProductCost) | **PUT** /v2/amicited/eshop-settings/product-costs/current | Set Eshop Product Cost |
| [**setEshopProductCosts()**](AmICitedEshopSettingsApi.md#setEshopProductCosts) | **PUT** /v2/amicited/eshop-settings/product-costs/current/batch | Set Eshop Product Costs |
| [**updateEshopSettings()**](AmICitedEshopSettingsApi.md#updateEshopSettings) | **PUT** /v2/amicited/eshop-settings | Update Eshop Settings |
| [**upsertEshopCostInputs()**](AmICitedEshopSettingsApi.md#upsertEshopCostInputs) | **PUT** /v2/amicited/eshop-settings/cost-inputs | Upsert Eshop Cost Inputs |
| [**upsertEshopCustomCost()**](AmICitedEshopSettingsApi.md#upsertEshopCustomCost) | **PUT** /v2/amicited/eshop-settings/custom-costs | Upsert Eshop Custom Cost |
| [**upsertEshopPaymentMap()**](AmICitedEshopSettingsApi.md#upsertEshopPaymentMap) | **PUT** /v2/amicited/eshop-settings/payment-map | Upsert Eshop Payment Map |
| [**upsertEshopProductCost()**](AmICitedEshopSettingsApi.md#upsertEshopProductCost) | **PUT** /v2/amicited/eshop-settings/product-costs | Upsert Eshop Product Cost |
| [**upsertEshopProfitPlan()**](AmICitedEshopSettingsApi.md#upsertEshopProfitPlan) | **PUT** /v2/amicited/eshop-settings/profit-plans | Upsert Eshop Profit Plan |
| [**upsertEshopStatusMap()**](AmICitedEshopSettingsApi.md#upsertEshopStatusMap) | **PUT** /v2/amicited/eshop-settings/status-map | Upsert Eshop Status Map |
| [**upsertMarketingChannel()**](AmICitedEshopSettingsApi.md#upsertMarketingChannel) | **PUT** /v2/amicited/eshop-settings/marketing-channels | Upsert Marketing Channel |


## `clearMarketingChannelDays()`

```php
clearMarketingChannelDays($channel_id, $workspace_id, $domain_id)
```

Clear Marketing Channel Days

Remove every imported daily row of one channel.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$channel_id = 'channel_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $apiInstance->clearMarketingChannelDays($channel_id, $workspace_id, $domain_id);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->clearMarketingChannelDays: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **channel_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteEshopCostInputs()`

```php
deleteEshopCostInputs($effective_from, $workspace_id, $domain_id)
```

Delete Eshop Cost Inputs

Delete one cost-input period.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$effective_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $apiInstance->deleteEshopCostInputs($effective_from, $workspace_id, $domain_id);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->deleteEshopCostInputs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **effective_from** | **\DateTime**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteEshopCustomCost()`

```php
deleteEshopCustomCost($cost_id, $workspace_id, $domain_id)
```

Delete Eshop Custom Cost

Delete one custom cost.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$cost_id = 'cost_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $apiInstance->deleteEshopCustomCost($cost_id, $workspace_id, $domain_id);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->deleteEshopCustomCost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **cost_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteEshopProductCost()`

```php
deleteEshopProductCost($effective_from, $workspace_id, $domain_id, $product_key)
```

Delete Eshop Product Cost

Delete one product's cost period.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$effective_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$product_key = 'product_key_example'; // string

try {
    $apiInstance->deleteEshopProductCost($effective_from, $workspace_id, $domain_id, $product_key);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->deleteEshopProductCost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **effective_from** | **\DateTime**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **product_key** | **string**|  | |

### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteEshopProfitPlan()`

```php
deleteEshopProfitPlan($period_start, $workspace_id, $domain_id)
```

Delete Eshop Profit Plan

Delete one profit-plan period.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$period_start = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $apiInstance->deleteEshopProfitPlan($period_start, $workspace_id, $domain_id);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->deleteEshopProfitPlan: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **period_start** | **\DateTime**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteMarketingChannel()`

```php
deleteMarketingChannel($channel_id, $workspace_id, $domain_id)
```

Delete Marketing Channel

Delete a channel and its daily rows; its costs stay, unassigned.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$channel_id = 'channel_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $apiInstance->deleteMarketingChannel($channel_id, $workspace_id, $domain_id);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->deleteMarketingChannel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **channel_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `exportEshopCustomCosts()`

```php
exportEshopCustomCosts($workspace_id, $domain_id): mixed
```

Export Eshop Custom Costs

Download the domain's whole custom cost table as CSV.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->exportEshopCustomCosts($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->exportEshopCustomCosts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

**mixed**

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `exportEshopProductCosts()`

```php
exportEshopProductCosts($workspace_id, $domain_id): mixed
```

Export Eshop Product Costs

Download the domain's complete cost table as CSV.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->exportEshopProductCosts($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->exportEshopProductCosts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

**mixed**

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `exportMarketingChannelDays()`

```php
exportMarketingChannelDays($channel_id, $workspace_id, $domain_id): mixed
```

Export Marketing Channel Days

Download a channel's daily rows as the CSV the import accepts.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$channel_id = 'channel_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->exportMarketingChannelDays($channel_id, $workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->exportMarketingChannelDays: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **channel_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

**mixed**

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCurrentEshopProfitPlan()`

```php
getCurrentEshopProfitPlan($workspace_id, $domain_id): \FlowHunt\Model\AmICitedEshopProfitPlanResponse
```

Get Current Eshop Profit Plan

Return the profit plan covering today, or null when none does.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->getCurrentEshopProfitPlan($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->getCurrentEshopProfitPlan: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AmICitedEshopProfitPlanResponse**](../Model/AmICitedEshopProfitPlanResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getEshopSettings()`

```php
getEshopSettings($workspace_id, $domain_id): \FlowHunt\Model\AmICitedEshopSettingsResponse
```

Get Eshop Settings

Return a domain's reporting currency and exchange rates.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->getEshopSettings($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->getEshopSettings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AmICitedEshopSettingsResponse**](../Model/AmICitedEshopSettingsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `importEshopCustomCosts()`

```php
importEshopCustomCosts($workspace_id, $domain_id, $file): \FlowHunt\Model\AmICitedEshopProductCostImportResponse
```

Import Eshop Custom Costs

Replace the domain's custom costs with an uploaded file.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$file = '/path/to/file.txt'; // \SplFileObject | CSV matching the export's header

try {
    $result = $apiInstance->importEshopCustomCosts($workspace_id, $domain_id, $file);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->importEshopCustomCosts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **file** | **\SplFileObject****\SplFileObject**| CSV matching the export&#39;s header | |

### Return type

[**\FlowHunt\Model\AmICitedEshopProductCostImportResponse**](../Model/AmICitedEshopProductCostImportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `importEshopProductCosts()`

```php
importEshopProductCosts($workspace_id, $domain_id, $file): \FlowHunt\Model\AmICitedEshopProductCostImportResponse
```

Import Eshop Product Costs

Replace the domain's cost table with an uploaded file.  The whole file is read before anything is written, because the import is all-or-nothing: a partially applied cost table computes margins from a mixture of two versions with nothing recording which line came from which.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$file = '/path/to/file.txt'; // \SplFileObject | CSV matching the export's header

try {
    $result = $apiInstance->importEshopProductCosts($workspace_id, $domain_id, $file);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->importEshopProductCosts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **file** | **\SplFileObject****\SplFileObject**| CSV matching the export&#39;s header | |

### Return type

[**\FlowHunt\Model\AmICitedEshopProductCostImportResponse**](../Model/AmICitedEshopProductCostImportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `importMarketingChannelDays()`

```php
importMarketingChannelDays($channel_id, $workspace_id, $domain_id, $file): \FlowHunt\Model\AmICitedMarketingChannelDayImportResponse
```

Import Marketing Channel Days

Replace a channel's daily rows over the dates the file covers.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$channel_id = 'channel_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$file = '/path/to/file.txt'; // \SplFileObject | CSV: date, spend, and optionally sub_label, clicks, ...

try {
    $result = $apiInstance->importMarketingChannelDays($channel_id, $workspace_id, $domain_id, $file);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->importMarketingChannelDays: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **channel_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **file** | **\SplFileObject****\SplFileObject**| CSV: date, spend, and optionally sub_label, clicks, ... | |

### Return type

[**\FlowHunt\Model\AmICitedMarketingChannelDayImportResponse**](../Model/AmICitedMarketingChannelDayImportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `importMarketingChannels()`

```php
importMarketingChannels($workspace_id, $domain_id, $file): \FlowHunt\Model\AmICitedEshopProductCostImportResponse
```

Import Marketing Channels

Create or update channels from a list file, matched by name.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$file = '/path/to/file.txt'; // \SplFileObject | CSV: name, kind, optional ad_platform

try {
    $result = $apiInstance->importMarketingChannels($workspace_id, $domain_id, $file);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->importMarketingChannels: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **file** | **\SplFileObject****\SplFileObject**| CSV: name, kind, optional ad_platform | |

### Return type

[**\FlowHunt\Model\AmICitedEshopProductCostImportResponse**](../Model/AmICitedEshopProductCostImportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listEshopCostInputs()`

```php
listEshopCostInputs($workspace_id, $domain_id): \FlowHunt\Model\AmICitedEshopCostInputsResponse[]
```

List Eshop Cost Inputs

List every cost-input period for a domain, oldest first.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->listEshopCostInputs($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->listEshopCostInputs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AmICitedEshopCostInputsResponse[]**](../Model/AmICitedEshopCostInputsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listEshopCostsInForce()`

```php
listEshopCostsInForce($workspace_id, $domain_id): \FlowHunt\Model\AmICitedEshopProductCostInForceResponse[]
```

List Eshop Costs In Force

List each product's cost as it stands today, one row per product.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->listEshopCostsInForce($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->listEshopCostsInForce: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AmICitedEshopProductCostInForceResponse[]**](../Model/AmICitedEshopProductCostInForceResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listEshopCostsOverlapping()`

```php
listEshopCostsOverlapping($workspace_id, $domain_id, $start, $end): \FlowHunt\Model\AmICitedEshopProductCostResponse[]
```

List Eshop Costs Overlapping

List every cost period touching a window, for the per-product charts.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$start = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window

try {
    $result = $apiInstance->listEshopCostsOverlapping($workspace_id, $domain_id, $start, $end);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->listEshopCostsOverlapping: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **start** | **\DateTime**| First day of the window | |
| **end** | **\DateTime**| Last day of the window | |

### Return type

[**\FlowHunt\Model\AmICitedEshopProductCostResponse[]**](../Model/AmICitedEshopProductCostResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listEshopCurrencies()`

```php
listEshopCurrencies($workspace_id, $domain_id, $start, $end, $comparison_end): \FlowHunt\Model\AmICitedEshopCurrencyResponse[]
```

List Eshop Currencies

List every published currency with its history over a window.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$start = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window
$comparison_end = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the period rates are compared against

try {
    $result = $apiInstance->listEshopCurrencies($workspace_id, $domain_id, $start, $end, $comparison_end);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->listEshopCurrencies: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **start** | **\DateTime**| First day of the window | [optional] |
| **end** | **\DateTime**| Last day of the window | [optional] |
| **comparison_end** | **\DateTime**| Last day of the period rates are compared against | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedEshopCurrencyResponse[]**](../Model/AmICitedEshopCurrencyResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listEshopCustomCosts()`

```php
listEshopCustomCosts($workspace_id, $domain_id): \FlowHunt\Model\AmICitedEshopCustomCostResponse[]
```

List Eshop Custom Costs

List every cost no order line explains.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->listEshopCustomCosts($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->listEshopCustomCosts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AmICitedEshopCustomCostResponse[]**](../Model/AmICitedEshopCustomCostResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listEshopPaymentMap()`

```php
listEshopPaymentMap($workspace_id, $domain_id): \FlowHunt\Model\AmICitedEshopPaymentMapResponse[]
```

List Eshop Payment Map

List every mapped payment method for a domain.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->listEshopPaymentMap($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->listEshopPaymentMap: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AmICitedEshopPaymentMapResponse[]**](../Model/AmICitedEshopPaymentMapResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listEshopProductCosts()`

```php
listEshopProductCosts($workspace_id, $domain_id, $offset, $limit): \FlowHunt\Model\AmICitedEshopProductCostsPageResponse
```

List Eshop Product Costs

List one page of purchase costs with the total row count.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->listEshopProductCosts($workspace_id, $domain_id, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->listEshopProductCosts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AmICitedEshopProductCostsPageResponse**](../Model/AmICitedEshopProductCostsPageResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listEshopProfitPlans()`

```php
listEshopProfitPlans($workspace_id, $domain_id): \FlowHunt\Model\AmICitedEshopProfitPlanResponse[]
```

List Eshop Profit Plans

List every profit-plan period for a domain, oldest first.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->listEshopProfitPlans($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->listEshopProfitPlans: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AmICitedEshopProfitPlanResponse[]**](../Model/AmICitedEshopProfitPlanResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listEshopStatusMap()`

```php
listEshopStatusMap($workspace_id, $domain_id): \FlowHunt\Model\AmICitedEshopStatusMapResponse[]
```

List Eshop Status Map

List every mapped order status for a domain.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->listEshopStatusMap($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->listEshopStatusMap: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AmICitedEshopStatusMapResponse[]**](../Model/AmICitedEshopStatusMapResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listMarketingChannelDays()`

```php
listMarketingChannelDays($channel_id, $workspace_id, $domain_id): \FlowHunt\Model\AmICitedMarketingChannelDayResponse[]
```

List Marketing Channel Days

List every imported daily row of one channel, oldest first.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$channel_id = 'channel_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->listMarketingChannelDays($channel_id, $workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->listMarketingChannelDays: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **channel_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AmICitedMarketingChannelDayResponse[]**](../Model/AmICitedMarketingChannelDayResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listMarketingChannels()`

```php
listMarketingChannels($workspace_id, $domain_id): \FlowHunt\Model\AmICitedMarketingChannelResponse[]
```

List Marketing Channels

List the domain's custom marketing channels.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->listMarketingChannels($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->listMarketingChannels: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AmICitedMarketingChannelResponse[]**](../Model/AmICitedMarketingChannelResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setEshopCustomerIdentity()`

```php
setEshopCustomerIdentity($workspace_id, $domain_id, $am_i_cited_eshop_customer_identity_request): \FlowHunt\Model\AmICitedEshopSettingsResponse
```

Set Eshop Customer Identity

Record whether this shop's customers may be stored as themselves.  Separate from the settings PUT because it is answered while the shop is being connected, before a reporting currency exists to send with it.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$am_i_cited_eshop_customer_identity_request = new \FlowHunt\Model\AmICitedEshopCustomerIdentityRequest(); // \FlowHunt\Model\AmICitedEshopCustomerIdentityRequest

try {
    $result = $apiInstance->setEshopCustomerIdentity($workspace_id, $domain_id, $am_i_cited_eshop_customer_identity_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->setEshopCustomerIdentity: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **am_i_cited_eshop_customer_identity_request** | [**\FlowHunt\Model\AmICitedEshopCustomerIdentityRequest**](../Model/AmICitedEshopCustomerIdentityRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedEshopSettingsResponse**](../Model/AmICitedEshopSettingsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setEshopProductCost()`

```php
setEshopProductCost($workspace_id, $domain_id, $am_i_cited_eshop_product_cost_set_request): \FlowHunt\Model\AmICitedEshopProductCostResponse
```

Set Eshop Product Cost

Record what a product costs from today, keeping what it cost before.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$am_i_cited_eshop_product_cost_set_request = new \FlowHunt\Model\AmICitedEshopProductCostSetRequest(); // \FlowHunt\Model\AmICitedEshopProductCostSetRequest

try {
    $result = $apiInstance->setEshopProductCost($workspace_id, $domain_id, $am_i_cited_eshop_product_cost_set_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->setEshopProductCost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **am_i_cited_eshop_product_cost_set_request** | [**\FlowHunt\Model\AmICitedEshopProductCostSetRequest**](../Model/AmICitedEshopProductCostSetRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedEshopProductCostResponse**](../Model/AmICitedEshopProductCostResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setEshopProductCosts()`

```php
setEshopProductCosts($workspace_id, $domain_id, $am_i_cited_eshop_product_cost_batch_request): \FlowHunt\Model\AmICitedEshopProductCostBatchResponse
```

Set Eshop Product Costs

Record several products' costs from today, keeping their history.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$am_i_cited_eshop_product_cost_batch_request = new \FlowHunt\Model\AmICitedEshopProductCostBatchRequest(); // \FlowHunt\Model\AmICitedEshopProductCostBatchRequest

try {
    $result = $apiInstance->setEshopProductCosts($workspace_id, $domain_id, $am_i_cited_eshop_product_cost_batch_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->setEshopProductCosts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **am_i_cited_eshop_product_cost_batch_request** | [**\FlowHunt\Model\AmICitedEshopProductCostBatchRequest**](../Model/AmICitedEshopProductCostBatchRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedEshopProductCostBatchResponse**](../Model/AmICitedEshopProductCostBatchResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateEshopSettings()`

```php
updateEshopSettings($workspace_id, $domain_id, $am_i_cited_eshop_settings_update_request): \FlowHunt\Model\AmICitedEshopSettingsResponse
```

Update Eshop Settings

Set a domain's reporting currency and exchange rates.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$am_i_cited_eshop_settings_update_request = new \FlowHunt\Model\AmICitedEshopSettingsUpdateRequest(); // \FlowHunt\Model\AmICitedEshopSettingsUpdateRequest

try {
    $result = $apiInstance->updateEshopSettings($workspace_id, $domain_id, $am_i_cited_eshop_settings_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->updateEshopSettings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **am_i_cited_eshop_settings_update_request** | [**\FlowHunt\Model\AmICitedEshopSettingsUpdateRequest**](../Model/AmICitedEshopSettingsUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedEshopSettingsResponse**](../Model/AmICitedEshopSettingsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `upsertEshopCostInputs()`

```php
upsertEshopCostInputs($workspace_id, $domain_id, $am_i_cited_eshop_cost_inputs_upsert_request): \FlowHunt\Model\AmICitedEshopCostInputsResponse
```

Upsert Eshop Cost Inputs

Create or replace one cost-input period.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$am_i_cited_eshop_cost_inputs_upsert_request = new \FlowHunt\Model\AmICitedEshopCostInputsUpsertRequest(); // \FlowHunt\Model\AmICitedEshopCostInputsUpsertRequest

try {
    $result = $apiInstance->upsertEshopCostInputs($workspace_id, $domain_id, $am_i_cited_eshop_cost_inputs_upsert_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->upsertEshopCostInputs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **am_i_cited_eshop_cost_inputs_upsert_request** | [**\FlowHunt\Model\AmICitedEshopCostInputsUpsertRequest**](../Model/AmICitedEshopCostInputsUpsertRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedEshopCostInputsResponse**](../Model/AmICitedEshopCostInputsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `upsertEshopCustomCost()`

```php
upsertEshopCustomCost($workspace_id, $domain_id, $am_i_cited_eshop_custom_cost_upsert_request): \FlowHunt\Model\AmICitedEshopCustomCostResponse
```

Upsert Eshop Custom Cost

Create or edit one custom cost.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$am_i_cited_eshop_custom_cost_upsert_request = new \FlowHunt\Model\AmICitedEshopCustomCostUpsertRequest(); // \FlowHunt\Model\AmICitedEshopCustomCostUpsertRequest

try {
    $result = $apiInstance->upsertEshopCustomCost($workspace_id, $domain_id, $am_i_cited_eshop_custom_cost_upsert_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->upsertEshopCustomCost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **am_i_cited_eshop_custom_cost_upsert_request** | [**\FlowHunt\Model\AmICitedEshopCustomCostUpsertRequest**](../Model/AmICitedEshopCustomCostUpsertRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedEshopCustomCostResponse**](../Model/AmICitedEshopCustomCostResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `upsertEshopPaymentMap()`

```php
upsertEshopPaymentMap($workspace_id, $domain_id, $am_i_cited_eshop_payment_map_upsert_request): \FlowHunt\Model\AmICitedEshopPaymentMapResponse[]
```

Upsert Eshop Payment Map

Create or replace mapped payment methods for one platform.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$am_i_cited_eshop_payment_map_upsert_request = new \FlowHunt\Model\AmICitedEshopPaymentMapUpsertRequest(); // \FlowHunt\Model\AmICitedEshopPaymentMapUpsertRequest

try {
    $result = $apiInstance->upsertEshopPaymentMap($workspace_id, $domain_id, $am_i_cited_eshop_payment_map_upsert_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->upsertEshopPaymentMap: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **am_i_cited_eshop_payment_map_upsert_request** | [**\FlowHunt\Model\AmICitedEshopPaymentMapUpsertRequest**](../Model/AmICitedEshopPaymentMapUpsertRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedEshopPaymentMapResponse[]**](../Model/AmICitedEshopPaymentMapResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `upsertEshopProductCost()`

```php
upsertEshopProductCost($workspace_id, $domain_id, $am_i_cited_eshop_product_cost_upsert_request): \FlowHunt\Model\AmICitedEshopProductCostResponse
```

Upsert Eshop Product Cost

Create or replace one product's cost for one period.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$am_i_cited_eshop_product_cost_upsert_request = new \FlowHunt\Model\AmICitedEshopProductCostUpsertRequest(); // \FlowHunt\Model\AmICitedEshopProductCostUpsertRequest

try {
    $result = $apiInstance->upsertEshopProductCost($workspace_id, $domain_id, $am_i_cited_eshop_product_cost_upsert_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->upsertEshopProductCost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **am_i_cited_eshop_product_cost_upsert_request** | [**\FlowHunt\Model\AmICitedEshopProductCostUpsertRequest**](../Model/AmICitedEshopProductCostUpsertRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedEshopProductCostResponse**](../Model/AmICitedEshopProductCostResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `upsertEshopProfitPlan()`

```php
upsertEshopProfitPlan($workspace_id, $domain_id, $am_i_cited_eshop_profit_plan_upsert_request): \FlowHunt\Model\AmICitedEshopProfitPlanResponse
```

Upsert Eshop Profit Plan

Create or replace one profit-plan period.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$am_i_cited_eshop_profit_plan_upsert_request = new \FlowHunt\Model\AmICitedEshopProfitPlanUpsertRequest(); // \FlowHunt\Model\AmICitedEshopProfitPlanUpsertRequest

try {
    $result = $apiInstance->upsertEshopProfitPlan($workspace_id, $domain_id, $am_i_cited_eshop_profit_plan_upsert_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->upsertEshopProfitPlan: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **am_i_cited_eshop_profit_plan_upsert_request** | [**\FlowHunt\Model\AmICitedEshopProfitPlanUpsertRequest**](../Model/AmICitedEshopProfitPlanUpsertRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedEshopProfitPlanResponse**](../Model/AmICitedEshopProfitPlanResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `upsertEshopStatusMap()`

```php
upsertEshopStatusMap($workspace_id, $domain_id, $am_i_cited_eshop_status_map_upsert_request): \FlowHunt\Model\AmICitedEshopStatusMapResponse[]
```

Upsert Eshop Status Map

Create or replace mapped order statuses for one platform.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$am_i_cited_eshop_status_map_upsert_request = new \FlowHunt\Model\AmICitedEshopStatusMapUpsertRequest(); // \FlowHunt\Model\AmICitedEshopStatusMapUpsertRequest

try {
    $result = $apiInstance->upsertEshopStatusMap($workspace_id, $domain_id, $am_i_cited_eshop_status_map_upsert_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->upsertEshopStatusMap: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **am_i_cited_eshop_status_map_upsert_request** | [**\FlowHunt\Model\AmICitedEshopStatusMapUpsertRequest**](../Model/AmICitedEshopStatusMapUpsertRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedEshopStatusMapResponse[]**](../Model/AmICitedEshopStatusMapResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `upsertMarketingChannel()`

```php
upsertMarketingChannel($workspace_id, $domain_id, $am_i_cited_marketing_channel_upsert_request): \FlowHunt\Model\AmICitedMarketingChannelResponse
```

Upsert Marketing Channel

Create or edit one marketing channel.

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


$apiInstance = new FlowHunt\Api\AmICitedEshopSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$am_i_cited_marketing_channel_upsert_request = new \FlowHunt\Model\AmICitedMarketingChannelUpsertRequest(); // \FlowHunt\Model\AmICitedMarketingChannelUpsertRequest

try {
    $result = $apiInstance->upsertMarketingChannel($workspace_id, $domain_id, $am_i_cited_marketing_channel_upsert_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedEshopSettingsApi->upsertMarketingChannel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **am_i_cited_marketing_channel_upsert_request** | [**\FlowHunt\Model\AmICitedMarketingChannelUpsertRequest**](../Model/AmICitedMarketingChannelUpsertRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedMarketingChannelResponse**](../Model/AmICitedMarketingChannelResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
