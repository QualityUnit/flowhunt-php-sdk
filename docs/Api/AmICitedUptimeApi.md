# FlowHunt\AmICitedUptimeApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**acknowledgeHeartbeatIncident()**](AmICitedUptimeApi.md#acknowledgeHeartbeatIncident) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/incidents/{incident_id}/acknowledge | Acknowledge Heartbeat Incident |
| [**acknowledgeUptimeIncident()**](AmICitedUptimeApi.md#acknowledgeUptimeIncident) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/incidents/{incident_id}/acknowledge | Acknowledge Uptime Incident |
| [**createHeartbeatMonitor()**](AmICitedUptimeApi.md#createHeartbeatMonitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats | Create Heartbeat Monitor |
| [**createMaintenanceWindow()**](AmICitedUptimeApi.md#createMaintenanceWindow) | **POST** /v2/amicited/uptime/maintenance-windows | Create Maintenance Window |
| [**createUptimeMonitor()**](AmICitedUptimeApi.md#createUptimeMonitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors | Create Uptime Monitor |
| [**deleteHeartbeatMonitor()**](AmICitedUptimeApi.md#deleteHeartbeatMonitor) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id} | Delete Heartbeat Monitor |
| [**deleteMaintenanceWindow()**](AmICitedUptimeApi.md#deleteMaintenanceWindow) | **DELETE** /v2/amicited/uptime/maintenance-windows/{window_id} | Delete Maintenance Window |
| [**deleteUptimeMonitor()**](AmICitedUptimeApi.md#deleteUptimeMonitor) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id} | Delete Uptime Monitor |
| [**enableHeartbeatBadge()**](AmICitedUptimeApi.md#enableHeartbeatBadge) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/badge | Enable Heartbeat Badge |
| [**enableUptimeBadge()**](AmICitedUptimeApi.md#enableUptimeBadge) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/badge | Enable Uptime Badge |
| [**getDomainUptimeIncidents()**](AmICitedUptimeApi.md#getDomainUptimeIncidents) | **GET** /v2/amicited/domains/{domain_id}/uptime/incidents | Get Domain Uptime Incidents |
| [**getHeartbeatDaily()**](AmICitedUptimeApi.md#getHeartbeatDaily) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/daily | Get Heartbeat Daily |
| [**getHeartbeatIncidents()**](AmICitedUptimeApi.md#getHeartbeatIncidents) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/incidents | Get Heartbeat Incidents |
| [**getHeartbeatIntraday()**](AmICitedUptimeApi.md#getHeartbeatIntraday) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/intraday | Get Heartbeat Intraday |
| [**getHeartbeatMonitor()**](AmICitedUptimeApi.md#getHeartbeatMonitor) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id} | Get Heartbeat Monitor |
| [**getPublicUptimeBadge()**](AmICitedUptimeApi.md#getPublicUptimeBadge) | **GET** /v2/public/amicited/uptime/badge/{badge_token}.svg | Get Public Uptime Badge |
| [**getPublicUptimeChart24h()**](AmICitedUptimeApi.md#getPublicUptimeChart24h) | **GET** /v2/public/amicited/uptime/badge/{badge_token}/chart-24h.svg | Get Public Uptime Chart 24H |
| [**getPublicUptimeChart90d()**](AmICitedUptimeApi.md#getPublicUptimeChart90d) | **GET** /v2/public/amicited/uptime/badge/{badge_token}/chart-90d.svg | Get Public Uptime Chart 90D |
| [**getUptimeCheckCounts()**](AmICitedUptimeApi.md#getUptimeCheckCounts) | **GET** /v2/amicited/domains/{domain_id}/uptime/check-counts | Get Uptime Check Counts |
| [**getUptimeDaily()**](AmICitedUptimeApi.md#getUptimeDaily) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/daily | Get Uptime Daily |
| [**getUptimeIncidents()**](AmICitedUptimeApi.md#getUptimeIncidents) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/incidents | Get Uptime Incidents |
| [**getUptimeIntraday()**](AmICitedUptimeApi.md#getUptimeIntraday) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/intraday | Get Uptime Intraday |
| [**getUptimeRecentChecks()**](AmICitedUptimeApi.md#getUptimeRecentChecks) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/checks | Get Uptime Recent Checks |
| [**getUptimeSlaReport()**](AmICitedUptimeApi.md#getUptimeSlaReport) | **GET** /v2/amicited/uptime/sla-report | Get Uptime Sla Report |
| [**getUptimeSummary()**](AmICitedUptimeApi.md#getUptimeSummary) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/summary | Get Uptime Summary |
| [**getUptimeTechnicalHealth()**](AmICitedUptimeApi.md#getUptimeTechnicalHealth) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/health | Get Uptime Technical Health |
| [**getUptimeTimeseries()**](AmICitedUptimeApi.md#getUptimeTimeseries) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/timeseries | Get Uptime Timeseries |
| [**heartbeatBadgeChart24h()**](AmICitedUptimeApi.md#heartbeatBadgeChart24h) | **GET** /v2/amicited/heartbeat/badge/{badge_token}/chart-24h.svg | Heartbeat Badge Chart 24H |
| [**heartbeatBadgeChart90d()**](AmICitedUptimeApi.md#heartbeatBadgeChart90d) | **GET** /v2/amicited/heartbeat/badge/{badge_token}/chart-90d.svg | Heartbeat Badge Chart 90D |
| [**heartbeatBadgeWidget()**](AmICitedUptimeApi.md#heartbeatBadgeWidget) | **GET** /v2/amicited/heartbeat/badge/{badge_token}/widget.svg | Heartbeat Badge Widget |
| [**heartbeatChart24h()**](AmICitedUptimeApi.md#heartbeatChart24h) | **GET** /v2/amicited/heartbeat/{ping_token}/chart-24h.svg | Heartbeat Chart 24H |
| [**heartbeatChart90d()**](AmICitedUptimeApi.md#heartbeatChart90d) | **GET** /v2/amicited/heartbeat/{ping_token}/chart-90d.svg | Heartbeat Chart 90D |
| [**heartbeatPixel()**](AmICitedUptimeApi.md#heartbeatPixel) | **GET** /v2/amicited/heartbeat/{ping_token}/pixel.gif | Heartbeat Pixel |
| [**heartbeatWidget()**](AmICitedUptimeApi.md#heartbeatWidget) | **GET** /v2/amicited/heartbeat/{ping_token}/widget.svg | Heartbeat Widget |
| [**listHeartbeatMonitors()**](AmICitedUptimeApi.md#listHeartbeatMonitors) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats | List Heartbeat Monitors |
| [**listMaintenanceWindows()**](AmICitedUptimeApi.md#listMaintenanceWindows) | **GET** /v2/amicited/uptime/maintenance-windows | List Maintenance Windows |
| [**listUptimeMonitors()**](AmICitedUptimeApi.md#listUptimeMonitors) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors | List Uptime Monitors |
| [**pauseUptimeMonitor()**](AmICitedUptimeApi.md#pauseUptimeMonitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/pause | Pause Uptime Monitor |
| [**pingHeartbeatGet()**](AmICitedUptimeApi.md#pingHeartbeatGet) | **GET** /v2/amicited/heartbeat/{ping_token} | Ping Heartbeat Get |
| [**pingHeartbeatPost()**](AmICitedUptimeApi.md#pingHeartbeatPost) | **POST** /v2/amicited/heartbeat/{ping_token} | Ping Heartbeat Post |
| [**resetHeartbeatToken()**](AmICitedUptimeApi.md#resetHeartbeatToken) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/reset-token | Reset Heartbeat Token |
| [**resumeUptimeMonitor()**](AmICitedUptimeApi.md#resumeUptimeMonitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/resume | Resume Uptime Monitor |
| [**revokeHeartbeatBadge()**](AmICitedUptimeApi.md#revokeHeartbeatBadge) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/badge | Revoke Heartbeat Badge |
| [**revokeUptimeBadge()**](AmICitedUptimeApi.md#revokeUptimeBadge) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/badge | Revoke Uptime Badge |
| [**setHeartbeatIncidentComment()**](AmICitedUptimeApi.md#setHeartbeatIncidentComment) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/incidents/{incident_id} | Set Heartbeat Incident Comment |
| [**setUptimeIncidentComment()**](AmICitedUptimeApi.md#setUptimeIncidentComment) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/incidents/{incident_id} | Set Uptime Incident Comment |
| [**testUptimeAlertChannel()**](AmICitedUptimeApi.md#testUptimeAlertChannel) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/alert-channels/test | Test Uptime Alert Channel |
| [**unsubscribeUptimeAlerts()**](AmICitedUptimeApi.md#unsubscribeUptimeAlerts) | **GET** /v2/amicited/uptime/unsubscribe | Unsubscribe Uptime Alerts |
| [**updateHeartbeatMonitor()**](AmICitedUptimeApi.md#updateHeartbeatMonitor) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id} | Update Heartbeat Monitor |
| [**updateMaintenanceWindow()**](AmICitedUptimeApi.md#updateMaintenanceWindow) | **PATCH** /v2/amicited/uptime/maintenance-windows/{window_id} | Update Maintenance Window |
| [**updateUptimeMonitor()**](AmICitedUptimeApi.md#updateUptimeMonitor) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id} | Update Uptime Monitor |


## `acknowledgeHeartbeatIncident()`

```php
acknowledgeHeartbeatIncident($domain_id, $heartbeat_id, $incident_id, $workspace_id): \FlowHunt\Model\Completed
```

Acknowledge Heartbeat Incident

Acknowledge a heartbeat incident so repeat alerts stop.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$heartbeat_id = 'heartbeat_id_example'; // string
$incident_id = 'incident_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->acknowledgeHeartbeatIncident($domain_id, $heartbeat_id, $incident_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->acknowledgeHeartbeatIncident: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **heartbeat_id** | **string**|  | |
| **incident_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\Completed**](../Model/Completed.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `acknowledgeUptimeIncident()`

```php
acknowledgeUptimeIncident($domain_id, $monitor_id, $incident_id, $workspace_id): \FlowHunt\Model\Completed
```

Acknowledge Uptime Incident

Acknowledge an incident so repeat alerts stop.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$monitor_id = 'monitor_id_example'; // string
$incident_id = 'incident_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->acknowledgeUptimeIncident($domain_id, $monitor_id, $incident_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->acknowledgeUptimeIncident: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **monitor_id** | **string**|  | |
| **incident_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\Completed**](../Model/Completed.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createHeartbeatMonitor()`

```php
createHeartbeatMonitor($domain_id, $workspace_id, $uptime_heartbeat_create_request): \FlowHunt\Model\UptimeHeartbeatSchema
```

Create Heartbeat Monitor

Create a heartbeat monitor.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$uptime_heartbeat_create_request = new \FlowHunt\Model\UptimeHeartbeatCreateRequest(); // \FlowHunt\Model\UptimeHeartbeatCreateRequest

try {
    $result = $apiInstance->createHeartbeatMonitor($domain_id, $workspace_id, $uptime_heartbeat_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->createHeartbeatMonitor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **uptime_heartbeat_create_request** | [**\FlowHunt\Model\UptimeHeartbeatCreateRequest**](../Model/UptimeHeartbeatCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\UptimeHeartbeatSchema**](../Model/UptimeHeartbeatSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createMaintenanceWindow()`

```php
createMaintenanceWindow($workspace_id, $uptime_maintenance_window_create_request): \FlowHunt\Model\UptimeMaintenanceWindowSchema
```

Create Maintenance Window

Create an uptime maintenance window.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$uptime_maintenance_window_create_request = new \FlowHunt\Model\UptimeMaintenanceWindowCreateRequest(); // \FlowHunt\Model\UptimeMaintenanceWindowCreateRequest

try {
    $result = $apiInstance->createMaintenanceWindow($workspace_id, $uptime_maintenance_window_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->createMaintenanceWindow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **uptime_maintenance_window_create_request** | [**\FlowHunt\Model\UptimeMaintenanceWindowCreateRequest**](../Model/UptimeMaintenanceWindowCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\UptimeMaintenanceWindowSchema**](../Model/UptimeMaintenanceWindowSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createUptimeMonitor()`

```php
createUptimeMonitor($domain_id, $workspace_id, $uptime_monitor_create_request): \FlowHunt\Model\UptimeMonitorSchema
```

Create Uptime Monitor

Create a homepage or arbitrary-URL monitor.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$uptime_monitor_create_request = new \FlowHunt\Model\UptimeMonitorCreateRequest(); // \FlowHunt\Model\UptimeMonitorCreateRequest

try {
    $result = $apiInstance->createUptimeMonitor($domain_id, $workspace_id, $uptime_monitor_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->createUptimeMonitor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **uptime_monitor_create_request** | [**\FlowHunt\Model\UptimeMonitorCreateRequest**](../Model/UptimeMonitorCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\UptimeMonitorSchema**](../Model/UptimeMonitorSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteHeartbeatMonitor()`

```php
deleteHeartbeatMonitor($domain_id, $heartbeat_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Heartbeat Monitor

Delete a heartbeat monitor.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$heartbeat_id = 'heartbeat_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->deleteHeartbeatMonitor($domain_id, $heartbeat_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->deleteHeartbeatMonitor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **heartbeat_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\Completed**](../Model/Completed.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteMaintenanceWindow()`

```php
deleteMaintenanceWindow($window_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Maintenance Window

Delete an uptime maintenance window.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$window_id = 'window_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->deleteMaintenanceWindow($window_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->deleteMaintenanceWindow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **window_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\Completed**](../Model/Completed.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteUptimeMonitor()`

```php
deleteUptimeMonitor($domain_id, $monitor_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Uptime Monitor

Delete a monitor row.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$monitor_id = 'monitor_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->deleteUptimeMonitor($domain_id, $monitor_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->deleteUptimeMonitor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **monitor_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\Completed**](../Model/Completed.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `enableHeartbeatBadge()`

```php
enableHeartbeatBadge($domain_id, $heartbeat_id, $workspace_id): \FlowHunt\Model\UptimeHeartbeatSchema
```

Enable Heartbeat Badge

Enable the read-only public badge token for a heartbeat monitor.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$heartbeat_id = 'heartbeat_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->enableHeartbeatBadge($domain_id, $heartbeat_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->enableHeartbeatBadge: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **heartbeat_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\UptimeHeartbeatSchema**](../Model/UptimeHeartbeatSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `enableUptimeBadge()`

```php
enableUptimeBadge($domain_id, $monitor_id, $workspace_id): \FlowHunt\Model\UptimeBadgeResponse
```

Enable Uptime Badge

Enable and return the public uptime badge URL for a monitor.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$monitor_id = 'monitor_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->enableUptimeBadge($domain_id, $monitor_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->enableUptimeBadge: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **monitor_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\UptimeBadgeResponse**](../Model/UptimeBadgeResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getDomainUptimeIncidents()`

```php
getDomainUptimeIncidents($domain_id, $workspace_id, $limit, $before_started_at, $before_incident_id): \FlowHunt\Model\UptimeIncidentsResponse
```

Get Domain Uptime Incidents

Every incident across the domain's monitors, most recent first.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$limit = 50; // int
$before_started_at = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$before_incident_id = 'before_incident_id_example'; // string

try {
    $result = $apiInstance->getDomainUptimeIncidents($domain_id, $workspace_id, $limit, $before_started_at, $before_incident_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->getDomainUptimeIncidents: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **limit** | **int**|  | [optional] [default to 50] |
| **before_started_at** | **\DateTime**|  | [optional] |
| **before_incident_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\UptimeIncidentsResponse**](../Model/UptimeIncidentsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getHeartbeatDaily()`

```php
getHeartbeatDaily($domain_id, $heartbeat_id, $workspace_id): \FlowHunt\Model\UptimeDailyStatusResponse
```

Get Heartbeat Daily

The 90-day heartbeat availability bar.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$heartbeat_id = 'heartbeat_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getHeartbeatDaily($domain_id, $heartbeat_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->getHeartbeatDaily: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **heartbeat_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\UptimeDailyStatusResponse**](../Model/UptimeDailyStatusResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getHeartbeatIncidents()`

```php
getHeartbeatIncidents($domain_id, $heartbeat_id, $workspace_id, $limit, $before_started_at, $before_incident_id): \FlowHunt\Model\UptimeIncidentsResponse
```

Get Heartbeat Incidents

Return a heartbeat monitor's incident timeline.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$heartbeat_id = 'heartbeat_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$limit = 50; // int
$before_started_at = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$before_incident_id = 'before_incident_id_example'; // string

try {
    $result = $apiInstance->getHeartbeatIncidents($domain_id, $heartbeat_id, $workspace_id, $limit, $before_started_at, $before_incident_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->getHeartbeatIncidents: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **heartbeat_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **limit** | **int**|  | [optional] [default to 50] |
| **before_started_at** | **\DateTime**|  | [optional] |
| **before_incident_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\UptimeIncidentsResponse**](../Model/UptimeIncidentsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getHeartbeatIntraday()`

```php
getHeartbeatIntraday($domain_id, $heartbeat_id, $workspace_id): \FlowHunt\Model\UptimeIntradayStatusResponse
```

Get Heartbeat Intraday

The 24h heartbeat availability bar (15-minute cells).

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$heartbeat_id = 'heartbeat_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getHeartbeatIntraday($domain_id, $heartbeat_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->getHeartbeatIntraday: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **heartbeat_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\UptimeIntradayStatusResponse**](../Model/UptimeIntradayStatusResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getHeartbeatMonitor()`

```php
getHeartbeatMonitor($domain_id, $heartbeat_id, $workspace_id): \FlowHunt\Model\UptimeHeartbeatSchema
```

Get Heartbeat Monitor

Return one heartbeat monitor.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$heartbeat_id = 'heartbeat_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getHeartbeatMonitor($domain_id, $heartbeat_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->getHeartbeatMonitor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **heartbeat_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\UptimeHeartbeatSchema**](../Model/UptimeHeartbeatSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPublicUptimeBadge()`

```php
getPublicUptimeBadge($badge_token)
```

Get Public Uptime Badge

Return a public SVG uptime badge for an opaque monitor token.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$badge_token = 'badge_token_example'; // string

try {
    $apiInstance->getPublicUptimeBadge($badge_token);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->getPublicUptimeBadge: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **badge_token** | **string**|  | |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPublicUptimeChart24h()`

```php
getPublicUptimeChart24h($badge_token)
```

Get Public Uptime Chart 24H

Return a public 24h availability bar SVG for an opaque monitor token.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$badge_token = 'badge_token_example'; // string

try {
    $apiInstance->getPublicUptimeChart24h($badge_token);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->getPublicUptimeChart24h: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **badge_token** | **string**|  | |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPublicUptimeChart90d()`

```php
getPublicUptimeChart90d($badge_token)
```

Get Public Uptime Chart 90D

Return a public 90-day availability bar SVG for an opaque monitor token.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$badge_token = 'badge_token_example'; // string

try {
    $apiInstance->getPublicUptimeChart90d($badge_token);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->getPublicUptimeChart90d: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **badge_token** | **string**|  | |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getUptimeCheckCounts()`

```php
getUptimeCheckCounts($domain_id, $workspace_id): \FlowHunt\Model\UptimeCheckCountsResponse
```

Get Uptime Check Counts

Per-monitor check counts over the last 24h for the domain.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getUptimeCheckCounts($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->getUptimeCheckCounts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\UptimeCheckCountsResponse**](../Model/UptimeCheckCountsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getUptimeDaily()`

```php
getUptimeDaily($domain_id, $monitor_id, $workspace_id): \FlowHunt\Model\UptimeDailyStatusResponse
```

Get Uptime Daily

The 90-day availability bar.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$monitor_id = 'monitor_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getUptimeDaily($domain_id, $monitor_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->getUptimeDaily: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **monitor_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\UptimeDailyStatusResponse**](../Model/UptimeDailyStatusResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getUptimeIncidents()`

```php
getUptimeIncidents($domain_id, $monitor_id, $workspace_id, $limit, $before_started_at, $before_incident_id): \FlowHunt\Model\UptimeIncidentsResponse
```

Get Uptime Incidents

A monitor's incident timeline, most recent first.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$monitor_id = 'monitor_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$limit = 50; // int
$before_started_at = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$before_incident_id = 'before_incident_id_example'; // string

try {
    $result = $apiInstance->getUptimeIncidents($domain_id, $monitor_id, $workspace_id, $limit, $before_started_at, $before_incident_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->getUptimeIncidents: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **monitor_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **limit** | **int**|  | [optional] [default to 50] |
| **before_started_at** | **\DateTime**|  | [optional] |
| **before_incident_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\UptimeIncidentsResponse**](../Model/UptimeIncidentsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getUptimeIntraday()`

```php
getUptimeIntraday($domain_id, $monitor_id, $workspace_id): \FlowHunt\Model\UptimeIntradayStatusResponse
```

Get Uptime Intraday

The 24h availability bar (15-minute cells).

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$monitor_id = 'monitor_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getUptimeIntraday($domain_id, $monitor_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->getUptimeIntraday: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **monitor_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\UptimeIntradayStatusResponse**](../Model/UptimeIntradayStatusResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getUptimeRecentChecks()`

```php
getUptimeRecentChecks($domain_id, $monitor_id, $workspace_id, $limit, $offset, $status, $min_response_bytes, $since, $until): \FlowHunt\Model\RecentChecksResponse
```

Get Uptime Recent Checks

A filtered, paginated page of individual checks, newest first.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$monitor_id = 'monitor_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$limit = 20; // int
$offset = 0; // int
$status = 'status_example'; // string | up / degraded / down / blocked
$min_response_bytes = 56; // int
$since = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | ISO lower bound
$until = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | ISO upper bound

try {
    $result = $apiInstance->getUptimeRecentChecks($domain_id, $monitor_id, $workspace_id, $limit, $offset, $status, $min_response_bytes, $since, $until);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->getUptimeRecentChecks: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **monitor_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **limit** | **int**|  | [optional] [default to 20] |
| **offset** | **int**|  | [optional] [default to 0] |
| **status** | **string**| up / degraded / down / blocked | [optional] |
| **min_response_bytes** | **int**|  | [optional] |
| **since** | **\DateTime**| ISO lower bound | [optional] |
| **until** | **\DateTime**| ISO upper bound | [optional] |

### Return type

[**\FlowHunt\Model\RecentChecksResponse**](../Model/RecentChecksResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getUptimeSlaReport()`

```php
getUptimeSlaReport($domain_id, $month, $workspace_id): \FlowHunt\Model\UptimeSlaReportResponse
```

Get Uptime Sla Report

Return a monthly SLA report for every monitor in a domain.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$month = 'month_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getUptimeSlaReport($domain_id, $month, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->getUptimeSlaReport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **month** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\UptimeSlaReportResponse**](../Model/UptimeSlaReportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getUptimeSummary()`

```php
getUptimeSummary($domain_id, $monitor_id, $workspace_id): \FlowHunt\Model\UptimeSummariesResponse
```

Get Uptime Summary

Uptime summaries for the standard windows (24h / 7d / 30d / 90d).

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$monitor_id = 'monitor_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getUptimeSummary($domain_id, $monitor_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->getUptimeSummary: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **monitor_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\UptimeSummariesResponse**](../Model/UptimeSummariesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getUptimeTechnicalHealth()`

```php
getUptimeTechnicalHealth($domain_id, $monitor_id, $workspace_id): \FlowHunt\Model\TechnicalHealthResponse
```

Get Uptime Technical Health

The monitor's latest SSL / DNS / domain-registration snapshot.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$monitor_id = 'monitor_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getUptimeTechnicalHealth($domain_id, $monitor_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->getUptimeTechnicalHealth: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **monitor_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\TechnicalHealthResponse**](../Model/TechnicalHealthResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getUptimeTimeseries()`

```php
getUptimeTimeseries($domain_id, $monitor_id, $workspace_id, $days): \FlowHunt\Model\UptimeTimeseriesResponse
```

Get Uptime Timeseries

Availability + response-time chart series over the window.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$monitor_id = 'monitor_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$days = 7; // int | Look-back window in days

try {
    $result = $apiInstance->getUptimeTimeseries($domain_id, $monitor_id, $workspace_id, $days);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->getUptimeTimeseries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **monitor_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **days** | **int**| Look-back window in days | [optional] [default to 7] |

### Return type

[**\FlowHunt\Model\UptimeTimeseriesResponse**](../Model/UptimeTimeseriesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `heartbeatBadgeChart24h()`

```php
heartbeatBadgeChart24h($badge_token)
```

Heartbeat Badge Chart 24H

Return a cacheable 24h availability bar SVG resolved by the badge token.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$badge_token = 'badge_token_example'; // string

try {
    $apiInstance->heartbeatBadgeChart24h($badge_token);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->heartbeatBadgeChart24h: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **badge_token** | **string**|  | |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `heartbeatBadgeChart90d()`

```php
heartbeatBadgeChart90d($badge_token)
```

Heartbeat Badge Chart 90D

Return a cacheable 90-day availability bar SVG resolved by the badge token.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$badge_token = 'badge_token_example'; // string

try {
    $apiInstance->heartbeatBadgeChart90d($badge_token);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->heartbeatBadgeChart90d: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **badge_token** | **string**|  | |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `heartbeatBadgeWidget()`

```php
heartbeatBadgeWidget($badge_token)
```

Heartbeat Badge Widget

Return a cacheable public SVG status badge resolved by the read-only badge token.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$badge_token = 'badge_token_example'; // string

try {
    $apiInstance->heartbeatBadgeWidget($badge_token);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->heartbeatBadgeWidget: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **badge_token** | **string**|  | |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `heartbeatChart24h()`

```php
heartbeatChart24h($ping_token)
```

Heartbeat Chart 24H

Return a cacheable 24h availability bar SVG for a heartbeat.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$ping_token = 'ping_token_example'; // string

try {
    $apiInstance->heartbeatChart24h($ping_token);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->heartbeatChart24h: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ping_token** | **string**|  | |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `heartbeatChart90d()`

```php
heartbeatChart90d($ping_token)
```

Heartbeat Chart 90D

Return a cacheable 90-day availability bar SVG for a heartbeat.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$ping_token = 'ping_token_example'; // string

try {
    $apiInstance->heartbeatChart90d($ping_token);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->heartbeatChart90d: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ping_token** | **string**|  | |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `heartbeatPixel()`

```php
heartbeatPixel($ping_token)
```

Heartbeat Pixel

Record a public ping and return a cacheable transparent pixel.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$ping_token = 'ping_token_example'; // string

try {
    $apiInstance->heartbeatPixel($ping_token);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->heartbeatPixel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ping_token** | **string**|  | |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `heartbeatWidget()`

```php
heartbeatWidget($ping_token)
```

Heartbeat Widget

Return a cacheable public SVG badge for a heartbeat status.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$ping_token = 'ping_token_example'; // string

try {
    $apiInstance->heartbeatWidget($ping_token);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->heartbeatWidget: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ping_token** | **string**|  | |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listHeartbeatMonitors()`

```php
listHeartbeatMonitors($domain_id, $workspace_id): \FlowHunt\Model\UptimeHeartbeatListResponse
```

List Heartbeat Monitors

Return the heartbeat monitors configured for the domain.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->listHeartbeatMonitors($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->listHeartbeatMonitors: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\UptimeHeartbeatListResponse**](../Model/UptimeHeartbeatListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listMaintenanceWindows()`

```php
listMaintenanceWindows($workspace_id): \FlowHunt\Model\UptimeMaintenanceWindowListResponse
```

List Maintenance Windows

Return uptime maintenance windows configured for the workspace.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->listMaintenanceWindows($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->listMaintenanceWindows: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\UptimeMaintenanceWindowListResponse**](../Model/UptimeMaintenanceWindowListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listUptimeMonitors()`

```php
listUptimeMonitors($domain_id, $workspace_id): \FlowHunt\Model\UptimeMonitorListResponse
```

List Uptime Monitors

Return the uptime monitors configured for the domain.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->listUptimeMonitors($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->listUptimeMonitors: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\UptimeMonitorListResponse**](../Model/UptimeMonitorListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `pauseUptimeMonitor()`

```php
pauseUptimeMonitor($domain_id, $monitor_id, $workspace_id): \FlowHunt\Model\UptimeMonitorSchema
```

Pause Uptime Monitor

Pause a monitor (checks stop; history is retained).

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$monitor_id = 'monitor_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->pauseUptimeMonitor($domain_id, $monitor_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->pauseUptimeMonitor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **monitor_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\UptimeMonitorSchema**](../Model/UptimeMonitorSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `pingHeartbeatGet()`

```php
pingHeartbeatGet($ping_token): mixed
```

Ping Heartbeat Get

Record a free public heartbeat ping via GET.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$ping_token = 'ping_token_example'; // string

try {
    $result = $apiInstance->pingHeartbeatGet($ping_token);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->pingHeartbeatGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ping_token** | **string**|  | |

### Return type

**mixed**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `pingHeartbeatPost()`

```php
pingHeartbeatPost($ping_token): mixed
```

Ping Heartbeat Post

Record a free public heartbeat ping via POST.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$ping_token = 'ping_token_example'; // string

try {
    $result = $apiInstance->pingHeartbeatPost($ping_token);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->pingHeartbeatPost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ping_token** | **string**|  | |

### Return type

**mixed**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `resetHeartbeatToken()`

```php
resetHeartbeatToken($domain_id, $heartbeat_id, $workspace_id): \FlowHunt\Model\UptimeHeartbeatSchema
```

Reset Heartbeat Token

Regenerate a heartbeat monitor's public ping token.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$heartbeat_id = 'heartbeat_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->resetHeartbeatToken($domain_id, $heartbeat_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->resetHeartbeatToken: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **heartbeat_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\UptimeHeartbeatSchema**](../Model/UptimeHeartbeatSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `resumeUptimeMonitor()`

```php
resumeUptimeMonitor($domain_id, $monitor_id, $workspace_id): \FlowHunt\Model\UptimeMonitorSchema
```

Resume Uptime Monitor

Resume a paused monitor.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$monitor_id = 'monitor_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->resumeUptimeMonitor($domain_id, $monitor_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->resumeUptimeMonitor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **monitor_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\UptimeMonitorSchema**](../Model/UptimeMonitorSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `revokeHeartbeatBadge()`

```php
revokeHeartbeatBadge($domain_id, $heartbeat_id, $workspace_id): \FlowHunt\Model\UptimeHeartbeatSchema
```

Revoke Heartbeat Badge

Revoke the public badge token of a heartbeat monitor.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$heartbeat_id = 'heartbeat_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->revokeHeartbeatBadge($domain_id, $heartbeat_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->revokeHeartbeatBadge: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **heartbeat_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\UptimeHeartbeatSchema**](../Model/UptimeHeartbeatSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `revokeUptimeBadge()`

```php
revokeUptimeBadge($domain_id, $monitor_id, $workspace_id): \FlowHunt\Model\Completed
```

Revoke Uptime Badge

Revoke the public uptime badge token for a monitor.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$monitor_id = 'monitor_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->revokeUptimeBadge($domain_id, $monitor_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->revokeUptimeBadge: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **monitor_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\Completed**](../Model/Completed.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setHeartbeatIncidentComment()`

```php
setHeartbeatIncidentComment($domain_id, $heartbeat_id, $incident_id, $workspace_id, $uptime_incident_comment_request): \FlowHunt\Model\Completed
```

Set Heartbeat Incident Comment

Set (or clear) the user's note on a heartbeat incident.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$heartbeat_id = 'heartbeat_id_example'; // string
$incident_id = 'incident_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$uptime_incident_comment_request = new \FlowHunt\Model\UptimeIncidentCommentRequest(); // \FlowHunt\Model\UptimeIncidentCommentRequest

try {
    $result = $apiInstance->setHeartbeatIncidentComment($domain_id, $heartbeat_id, $incident_id, $workspace_id, $uptime_incident_comment_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->setHeartbeatIncidentComment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **heartbeat_id** | **string**|  | |
| **incident_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **uptime_incident_comment_request** | [**\FlowHunt\Model\UptimeIncidentCommentRequest**](../Model/UptimeIncidentCommentRequest.md)|  | |

### Return type

[**\FlowHunt\Model\Completed**](../Model/Completed.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setUptimeIncidentComment()`

```php
setUptimeIncidentComment($domain_id, $monitor_id, $incident_id, $workspace_id, $uptime_incident_comment_request): \FlowHunt\Model\Completed
```

Set Uptime Incident Comment

Set (or clear) the user's comment on an incident.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$monitor_id = 'monitor_id_example'; // string
$incident_id = 'incident_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$uptime_incident_comment_request = new \FlowHunt\Model\UptimeIncidentCommentRequest(); // \FlowHunt\Model\UptimeIncidentCommentRequest

try {
    $result = $apiInstance->setUptimeIncidentComment($domain_id, $monitor_id, $incident_id, $workspace_id, $uptime_incident_comment_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->setUptimeIncidentComment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **monitor_id** | **string**|  | |
| **incident_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **uptime_incident_comment_request** | [**\FlowHunt\Model\UptimeIncidentCommentRequest**](../Model/UptimeIncidentCommentRequest.md)|  | |

### Return type

[**\FlowHunt\Model\Completed**](../Model/Completed.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `testUptimeAlertChannel()`

```php
testUptimeAlertChannel($domain_id, $monitor_id, $workspace_id, $uptime_alert_channel_test_request): \FlowHunt\Model\Completed
```

Test Uptime Alert Channel

Send one unsaved test notification to an alert channel.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$monitor_id = 'monitor_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$uptime_alert_channel_test_request = new \FlowHunt\Model\UptimeAlertChannelTestRequest(); // \FlowHunt\Model\UptimeAlertChannelTestRequest

try {
    $result = $apiInstance->testUptimeAlertChannel($domain_id, $monitor_id, $workspace_id, $uptime_alert_channel_test_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->testUptimeAlertChannel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **monitor_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **uptime_alert_channel_test_request** | [**\FlowHunt\Model\UptimeAlertChannelTestRequest**](../Model/UptimeAlertChannelTestRequest.md)|  | |

### Return type

[**\FlowHunt\Model\Completed**](../Model/Completed.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `unsubscribeUptimeAlerts()`

```php
unsubscribeUptimeAlerts($token): string
```

Unsubscribe Uptime Alerts

Unsubscribe a recipient from a monitor's alerts (from the email footer).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$token = 'token_example'; // string | Signed unsubscribe token

try {
    $result = $apiInstance->unsubscribeUptimeAlerts($token);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->unsubscribeUptimeAlerts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **token** | **string**| Signed unsubscribe token | |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/html`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateHeartbeatMonitor()`

```php
updateHeartbeatMonitor($domain_id, $heartbeat_id, $workspace_id, $uptime_heartbeat_update_request): \FlowHunt\Model\UptimeHeartbeatSchema
```

Update Heartbeat Monitor

Update a heartbeat monitor.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$heartbeat_id = 'heartbeat_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$uptime_heartbeat_update_request = new \FlowHunt\Model\UptimeHeartbeatUpdateRequest(); // \FlowHunt\Model\UptimeHeartbeatUpdateRequest

try {
    $result = $apiInstance->updateHeartbeatMonitor($domain_id, $heartbeat_id, $workspace_id, $uptime_heartbeat_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->updateHeartbeatMonitor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **heartbeat_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **uptime_heartbeat_update_request** | [**\FlowHunt\Model\UptimeHeartbeatUpdateRequest**](../Model/UptimeHeartbeatUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\UptimeHeartbeatSchema**](../Model/UptimeHeartbeatSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateMaintenanceWindow()`

```php
updateMaintenanceWindow($window_id, $workspace_id, $uptime_maintenance_window_update_request): \FlowHunt\Model\UptimeMaintenanceWindowSchema
```

Update Maintenance Window

Update an uptime maintenance window.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$window_id = 'window_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$uptime_maintenance_window_update_request = new \FlowHunt\Model\UptimeMaintenanceWindowUpdateRequest(); // \FlowHunt\Model\UptimeMaintenanceWindowUpdateRequest

try {
    $result = $apiInstance->updateMaintenanceWindow($window_id, $workspace_id, $uptime_maintenance_window_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->updateMaintenanceWindow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **window_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **uptime_maintenance_window_update_request** | [**\FlowHunt\Model\UptimeMaintenanceWindowUpdateRequest**](../Model/UptimeMaintenanceWindowUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\UptimeMaintenanceWindowSchema**](../Model/UptimeMaintenanceWindowSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateUptimeMonitor()`

```php
updateUptimeMonitor($domain_id, $monitor_id, $workspace_id, $uptime_monitor_update_request): \FlowHunt\Model\UptimeMonitorSchema
```

Update Uptime Monitor

Mutate a monitor's configuration fields.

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


$apiInstance = new FlowHunt\Api\AmICitedUptimeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$monitor_id = 'monitor_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$uptime_monitor_update_request = new \FlowHunt\Model\UptimeMonitorUpdateRequest(); // \FlowHunt\Model\UptimeMonitorUpdateRequest

try {
    $result = $apiInstance->updateUptimeMonitor($domain_id, $monitor_id, $workspace_id, $uptime_monitor_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedUptimeApi->updateUptimeMonitor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **monitor_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **uptime_monitor_update_request** | [**\FlowHunt\Model\UptimeMonitorUpdateRequest**](../Model/UptimeMonitorUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\UptimeMonitorSchema**](../Model/UptimeMonitorSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
