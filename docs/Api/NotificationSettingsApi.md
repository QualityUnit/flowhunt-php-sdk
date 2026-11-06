# FlowHunt\NotificationSettingsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getNotificationSettings()**](NotificationSettingsApi.md#getNotificationSettings) | **GET** /v2/settings/notifications | Get Notification Settings |
| [**listNotificationDeliveries()**](NotificationSettingsApi.md#listNotificationDeliveries) | **GET** /v2/settings/notification/deliveries | List Notification Deliveries |
| [**renderNotificationDelivery()**](NotificationSettingsApi.md#renderNotificationDelivery) | **GET** /v2/settings/notification/deliveries/{delivery_id}/html | Render Notification Delivery |
| [**updateNotificationSettings()**](NotificationSettingsApi.md#updateNotificationSettings) | **PUT** /v2/settings/notifications | Update Notification Settings |


## `getNotificationSettings()`

```php
getNotificationSettings($workspace_id): \FlowHunt\Model\NotificationSettingsResponse
```

Get Notification Settings

Get notification settings for the workspace.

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


$apiInstance = new FlowHunt\Api\NotificationSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getNotificationSettings($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NotificationSettingsApi->getNotificationSettings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\NotificationSettingsResponse**](../Model/NotificationSettingsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listNotificationDeliveries()`

```php
listNotificationDeliveries($workspace_id, $page, $page_size): \FlowHunt\Model\NotificationDeliveriesResponse
```

List Notification Deliveries

Return the authenticated user's notification delivery history.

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


$apiInstance = new FlowHunt\Api\NotificationSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$page = 1; // int
$page_size = 20; // int

try {
    $result = $apiInstance->listNotificationDeliveries($workspace_id, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NotificationSettingsApi->listNotificationDeliveries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **page** | **int**|  | [optional] [default to 1] |
| **page_size** | **int**|  | [optional] [default to 20] |

### Return type

[**\FlowHunt\Model\NotificationDeliveriesResponse**](../Model/NotificationDeliveriesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `renderNotificationDelivery()`

```php
renderNotificationDelivery($delivery_id, $workspace_id): \FlowHunt\Model\NotificationDeliveryHtmlResponse
```

Render Notification Delivery

Rebuild one notification delivery for its authenticated recipient.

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


$apiInstance = new FlowHunt\Api\NotificationSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$delivery_id = 'delivery_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->renderNotificationDelivery($delivery_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NotificationSettingsApi->renderNotificationDelivery: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **delivery_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\NotificationDeliveryHtmlResponse**](../Model/NotificationDeliveryHtmlResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateNotificationSettings()`

```php
updateNotificationSettings($workspace_id, $notification_settings_update_request): \FlowHunt\Model\NotificationSettingsResponse
```

Update Notification Settings

Update notification frequency, opt-outs, and recipients.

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


$apiInstance = new FlowHunt\Api\NotificationSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$notification_settings_update_request = new \FlowHunt\Model\NotificationSettingsUpdateRequest(); // \FlowHunt\Model\NotificationSettingsUpdateRequest

try {
    $result = $apiInstance->updateNotificationSettings($workspace_id, $notification_settings_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NotificationSettingsApi->updateNotificationSettings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **notification_settings_update_request** | [**\FlowHunt\Model\NotificationSettingsUpdateRequest**](../Model/NotificationSettingsUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\NotificationSettingsResponse**](../Model/NotificationSettingsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
