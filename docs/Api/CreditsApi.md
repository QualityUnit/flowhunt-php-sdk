# FlowHunt\CreditsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getCreditBalance()**](CreditsApi.md#getCreditBalance) | **GET** /v2/credits/balance | Get Credit Balance |
| [**getCreditSettings()**](CreditsApi.md#getCreditSettings) | **GET** /v2/credits/settings | Get Credit Settings |
| [**getDailyChartData()**](CreditsApi.md#getDailyChartData) | **POST** /v2/credits/daily/chart | Get Daily Chart Data |
| [**getDailyFlowChartData()**](CreditsApi.md#getDailyFlowChartData) | **POST** /v2/credits/daily/flow_chart | Get Daily Flow Chart Data |
| [**getWorkspaceCreditBalance()**](CreditsApi.md#getWorkspaceCreditBalance) | **GET** /v2/credits/workspace_balance | Get Workspace Credit Balance |
| [**searchCreditTransactions()**](CreditsApi.md#searchCreditTransactions) | **POST** /v2/credits/search | Search Credit Transactions |
| [**searchDailyCreditTransactions()**](CreditsApi.md#searchDailyCreditTransactions) | **POST** /v2/credits/search_daily | Search Daily Credit Transactions |
| [**updateAutoRecharge()**](CreditsApi.md#updateAutoRecharge) | **PUT** /v2/credits/auto-recharge | Update Auto Recharge |
| [**updateCreditAlert()**](CreditsApi.md#updateCreditAlert) | **PUT** /v2/credits/alert | Update Credit Alert |


## `getCreditBalance()`

```php
getCreditBalance(): \FlowHunt\Model\CreditBalanceResponse
```

Get Credit Balance

Get the credit balance for the current user.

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


$apiInstance = new FlowHunt\Api\CreditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getCreditBalance();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CreditsApi->getCreditBalance: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\FlowHunt\Model\CreditBalanceResponse**](../Model/CreditBalanceResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCreditSettings()`

```php
getCreditSettings(): \FlowHunt\Model\CreditSettingsResponse
```

Get Credit Settings

Get the auto-recharge and low-credit alert settings of the current user.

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


$apiInstance = new FlowHunt\Api\CreditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getCreditSettings();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CreditsApi->getCreditSettings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\FlowHunt\Model\CreditSettingsResponse**](../Model/CreditSettingsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getDailyChartData()`

```php
getDailyChartData($workspace_id, $credit_daily_chart_request): \FlowHunt\Model\CreditDailyChartResponse
```

Get Daily Chart Data

Get daily credit transactions aggregated for chart display.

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


$apiInstance = new FlowHunt\Api\CreditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$credit_daily_chart_request = new \FlowHunt\Model\CreditDailyChartRequest(); // \FlowHunt\Model\CreditDailyChartRequest

try {
    $result = $apiInstance->getDailyChartData($workspace_id, $credit_daily_chart_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CreditsApi->getDailyChartData: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **credit_daily_chart_request** | [**\FlowHunt\Model\CreditDailyChartRequest**](../Model/CreditDailyChartRequest.md)|  | |

### Return type

[**\FlowHunt\Model\CreditDailyChartResponse**](../Model/CreditDailyChartResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getDailyFlowChartData()`

```php
getDailyFlowChartData($workspace_id, $credit_daily_chart_request): \FlowHunt\Model\CreditDailyFlowChartResponse
```

Get Daily Flow Chart Data

Get per-flow ChatBot Message cost over time for the stacked chart.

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


$apiInstance = new FlowHunt\Api\CreditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$credit_daily_chart_request = new \FlowHunt\Model\CreditDailyChartRequest(); // \FlowHunt\Model\CreditDailyChartRequest

try {
    $result = $apiInstance->getDailyFlowChartData($workspace_id, $credit_daily_chart_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CreditsApi->getDailyFlowChartData: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **credit_daily_chart_request** | [**\FlowHunt\Model\CreditDailyChartRequest**](../Model/CreditDailyChartRequest.md)|  | |

### Return type

[**\FlowHunt\Model\CreditDailyFlowChartResponse**](../Model/CreditDailyFlowChartResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getWorkspaceCreditBalance()`

```php
getWorkspaceCreditBalance($workspace_id): \FlowHunt\Model\CreditBalanceResponse
```

Get Workspace Credit Balance

Get the credit balance for a workspace.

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


$apiInstance = new FlowHunt\Api\CreditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getWorkspaceCreditBalance($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CreditsApi->getWorkspaceCreditBalance: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\CreditBalanceResponse**](../Model/CreditBalanceResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchCreditTransactions()`

```php
searchCreditTransactions($workspace_id, $credit_transaction_search_request): \FlowHunt\Model\CreditTransactionResponse[]
```

Search Credit Transactions

Search for credit transactions based on criteria.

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


$apiInstance = new FlowHunt\Api\CreditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$credit_transaction_search_request = new \FlowHunt\Model\CreditTransactionSearchRequest(); // \FlowHunt\Model\CreditTransactionSearchRequest

try {
    $result = $apiInstance->searchCreditTransactions($workspace_id, $credit_transaction_search_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CreditsApi->searchCreditTransactions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **credit_transaction_search_request** | [**\FlowHunt\Model\CreditTransactionSearchRequest**](../Model/CreditTransactionSearchRequest.md)|  | |

### Return type

[**\FlowHunt\Model\CreditTransactionResponse[]**](../Model/CreditTransactionResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchDailyCreditTransactions()`

```php
searchDailyCreditTransactions($workspace_id, $credit_daily_transaction_search_request): \FlowHunt\Model\CreditDailyTransactionResponse[]
```

Search Daily Credit Transactions

Search for daily credit transactions based on criteria.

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


$apiInstance = new FlowHunt\Api\CreditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$credit_daily_transaction_search_request = new \FlowHunt\Model\CreditDailyTransactionSearchRequest(); // \FlowHunt\Model\CreditDailyTransactionSearchRequest

try {
    $result = $apiInstance->searchDailyCreditTransactions($workspace_id, $credit_daily_transaction_search_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CreditsApi->searchDailyCreditTransactions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **credit_daily_transaction_search_request** | [**\FlowHunt\Model\CreditDailyTransactionSearchRequest**](../Model/CreditDailyTransactionSearchRequest.md)|  | |

### Return type

[**\FlowHunt\Model\CreditDailyTransactionResponse[]**](../Model/CreditDailyTransactionResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateAutoRecharge()`

```php
updateAutoRecharge($auto_recharge_settings_request): \FlowHunt\Model\CreditSettingsResponse
```

Update Auto Recharge

Update the auto-recharge settings of the current user's account.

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


$apiInstance = new FlowHunt\Api\CreditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$auto_recharge_settings_request = new \FlowHunt\Model\AutoRechargeSettingsRequest(); // \FlowHunt\Model\AutoRechargeSettingsRequest

try {
    $result = $apiInstance->updateAutoRecharge($auto_recharge_settings_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CreditsApi->updateAutoRecharge: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **auto_recharge_settings_request** | [**\FlowHunt\Model\AutoRechargeSettingsRequest**](../Model/AutoRechargeSettingsRequest.md)|  | |

### Return type

[**\FlowHunt\Model\CreditSettingsResponse**](../Model/CreditSettingsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateCreditAlert()`

```php
updateCreditAlert($credit_alert_settings_request): \FlowHunt\Model\CreditSettingsResponse
```

Update Credit Alert

Update the low-credit alert threshold of the current user's account balance.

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


$apiInstance = new FlowHunt\Api\CreditsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$credit_alert_settings_request = new \FlowHunt\Model\CreditAlertSettingsRequest(); // \FlowHunt\Model\CreditAlertSettingsRequest

try {
    $result = $apiInstance->updateCreditAlert($credit_alert_settings_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CreditsApi->updateCreditAlert: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **credit_alert_settings_request** | [**\FlowHunt\Model\CreditAlertSettingsRequest**](../Model/CreditAlertSettingsRequest.md)|  | |

### Return type

[**\FlowHunt\Model\CreditSettingsResponse**](../Model/CreditSettingsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
