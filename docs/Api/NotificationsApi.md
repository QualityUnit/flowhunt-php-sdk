# FlowHunt\NotificationsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**cancelNotificationQueueForWorkspace()**](NotificationsApi.md#cancelNotificationQueueForWorkspace) | **DELETE** /v2/notifications/queue/workspaces/{target_workspace_id} | Cancel Notification Queue For Workspace |
| [**createSequenceStep()**](NotificationsApi.md#createSequenceStep) | **POST** /v2/notifications/marketing/sequence/steps | Create Sequence Step |
| [**deleteNotificationDelivery()**](NotificationsApi.md#deleteNotificationDelivery) | **DELETE** /v2/notifications/queue/history/{delivery_id} | Delete Notification Delivery |
| [**deleteSequenceStep()**](NotificationsApi.md#deleteSequenceStep) | **DELETE** /v2/notifications/marketing/sequence/steps/{step_id} | Delete Sequence Step |
| [**getDigestTrophy()**](NotificationsApi.md#getDigestTrophy) | **GET** /v2/public/notifications/digest-trophy.png | Get Digest Trophy |
| [**getMarketingAccess()**](NotificationsApi.md#getMarketingAccess) | **GET** /v2/notifications/marketing/access | Get Marketing Access |
| [**listNotificationDeliveryHistory()**](NotificationsApi.md#listNotificationDeliveryHistory) | **GET** /v2/notifications/queue/history | List Notification Delivery History |
| [**listNotificationDeliveryHistoryDaily()**](NotificationsApi.md#listNotificationDeliveryHistoryDaily) | **GET** /v2/notifications/queue/history/daily | List Notification Delivery History Daily |
| [**listNotificationQueueRecipients()**](NotificationsApi.md#listNotificationQueueRecipients) | **GET** /v2/notifications/queue/workspaces/{target_workspace_id}/recipients | List Notification Queue Recipients |
| [**listSequenceSteps()**](NotificationsApi.md#listSequenceSteps) | **GET** /v2/notifications/marketing/sequence/steps | List Sequence Steps |
| [**previewNotificationEmail()**](NotificationsApi.md#previewNotificationEmail) | **POST** /v2/notifications/queue/preview | Preview Notification Email |
| [**renderCampaignDraft()**](NotificationsApi.md#renderCampaignDraft) | **POST** /v2/notifications/marketing/render | Render Campaign Draft |
| [**renderNotificationDeliveryHistoryEmail()**](NotificationsApi.md#renderNotificationDeliveryHistoryEmail) | **GET** /v2/notifications/queue/history/{delivery_id}/email | Render Notification Delivery History Email |
| [**searchUsersForMarketing()**](NotificationsApi.md#searchUsersForMarketing) | **GET** /v2/notifications/search/users | Search Users For Marketing |
| [**searchWorkspacesForMarketing()**](NotificationsApi.md#searchWorkspacesForMarketing) | **GET** /v2/notifications/search/workspaces | Search Workspaces For Marketing |
| [**sendMarketingTestEmail()**](NotificationsApi.md#sendMarketingTestEmail) | **POST** /v2/notifications/marketing/send-test | Send Marketing Test Email |
| [**summarizeNotificationQueue()**](NotificationsApi.md#summarizeNotificationQueue) | **GET** /v2/notifications/queue/workspaces | Summarize Notification Queue |
| [**updateSequenceStep()**](NotificationsApi.md#updateSequenceStep) | **PUT** /v2/notifications/marketing/sequence/steps/{step_id} | Update Sequence Step |


## `cancelNotificationQueueForWorkspace()`

```php
cancelNotificationQueueForWorkspace($target_workspace_id, $workspace_id): \FlowHunt\Model\QueueCancelledResponse
```

Cancel Notification Queue For Workspace

Cancel everything queued for one workspace, so none of it is sent.  ``target_workspace_id`` is the workspace being cancelled; ``workspace_id`` stays the caller's own context, as on every sibling route.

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


$apiInstance = new FlowHunt\Api\NotificationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$target_workspace_id = 'target_workspace_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->cancelNotificationQueueForWorkspace($target_workspace_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NotificationsApi->cancelNotificationQueueForWorkspace: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **target_workspace_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\QueueCancelledResponse**](../Model/QueueCancelledResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createSequenceStep()`

```php
createSequenceStep($workspace_id, $sequence_step_request): \FlowHunt\Model\SequenceStepResponse
```

Create Sequence Step

Add one email to the sign-up sequence.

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


$apiInstance = new FlowHunt\Api\NotificationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$sequence_step_request = new \FlowHunt\Model\SequenceStepRequest(); // \FlowHunt\Model\SequenceStepRequest

try {
    $result = $apiInstance->createSequenceStep($workspace_id, $sequence_step_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NotificationsApi->createSequenceStep: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **sequence_step_request** | [**\FlowHunt\Model\SequenceStepRequest**](../Model/SequenceStepRequest.md)|  | |

### Return type

[**\FlowHunt\Model\SequenceStepResponse**](../Model/SequenceStepResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteNotificationDelivery()`

```php
deleteNotificationDelivery($delivery_id, $workspace_id)
```

Delete Notification Delivery

Remove one row from the delivery history.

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


$apiInstance = new FlowHunt\Api\NotificationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$delivery_id = 'delivery_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $apiInstance->deleteNotificationDelivery($delivery_id, $workspace_id);
} catch (Exception $e) {
    echo 'Exception when calling NotificationsApi->deleteNotificationDelivery: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **delivery_id** | **string**|  | |
| **workspace_id** | **string**|  | |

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

## `deleteSequenceStep()`

```php
deleteSequenceStep($step_id, $workspace_id)
```

Delete Sequence Step

Remove one email from the sign-up sequence.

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


$apiInstance = new FlowHunt\Api\NotificationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$step_id = 'step_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $apiInstance->deleteSequenceStep($step_id, $workspace_id);
} catch (Exception $e) {
    echo 'Exception when calling NotificationsApi->deleteSequenceStep: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **step_id** | **string**|  | |
| **workspace_id** | **string**|  | |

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

## `getDigestTrophy()`

```php
getDigestTrophy($d, $s, $n)
```

Get Digest Trophy

Serve the signed trophy PNG for a digest's domain list.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\NotificationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$d = 'd_example'; // string
$s = 's_example'; // string
$n = 'n_example'; // string

try {
    $apiInstance->getDigestTrophy($d, $s, $n);
} catch (Exception $e) {
    echo 'Exception when calling NotificationsApi->getDigestTrophy: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **d** | **string**|  | |
| **s** | **string**|  | |
| **n** | **string**|  | [optional] |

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

## `getMarketingAccess()`

```php
getMarketingAccess($workspace_id): \FlowHunt\Model\MarketingAccessResponse
```

Get Marketing Access

Whether the caller may use the Email Marketing console.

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


$apiInstance = new FlowHunt\Api\NotificationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getMarketingAccess($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NotificationsApi->getMarketingAccess: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\MarketingAccessResponse**](../Model/MarketingAccessResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listNotificationDeliveryHistory()`

```php
listNotificationDeliveryHistory($workspace_id, $search, $target_workspace_id, $status): \FlowHunt\Model\DeliveryHistoryResponse[]
```

List Notification Delivery History

What the dispatcher did lately — sends, failures and suppressions.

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


$apiInstance = new FlowHunt\Api\NotificationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$search = 'search_example'; // string
$target_workspace_id = 'target_workspace_id_example'; // string
$status = new \FlowHunt\Model\\FlowHunt\Model\NotificationDeliveryStatus(); // \FlowHunt\Model\NotificationDeliveryStatus

try {
    $result = $apiInstance->listNotificationDeliveryHistory($workspace_id, $search, $target_workspace_id, $status);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NotificationsApi->listNotificationDeliveryHistory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **search** | **string**|  | [optional] |
| **target_workspace_id** | **string**|  | [optional] |
| **status** | [**\FlowHunt\Model\NotificationDeliveryStatus**](../Model/.md)|  | [optional] |

### Return type

[**\FlowHunt\Model\DeliveryHistoryResponse[]**](../Model/DeliveryHistoryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listNotificationDeliveryHistoryDaily()`

```php
listNotificationDeliveryHistoryDaily($workspace_id, $search, $target_workspace_id): \FlowHunt\Model\DeliveryDailyCountResponse[]
```

List Notification Delivery History Daily

Dispatch outcomes per day over the retention window, for the chart.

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


$apiInstance = new FlowHunt\Api\NotificationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$search = 'search_example'; // string
$target_workspace_id = 'target_workspace_id_example'; // string

try {
    $result = $apiInstance->listNotificationDeliveryHistoryDaily($workspace_id, $search, $target_workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NotificationsApi->listNotificationDeliveryHistoryDaily: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **search** | **string**|  | [optional] |
| **target_workspace_id** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\DeliveryDailyCountResponse[]**](../Model/DeliveryDailyCountResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listNotificationQueueRecipients()`

```php
listNotificationQueueRecipients($target_workspace_id, $workspace_id): \FlowHunt\Model\QueueRecipientResponse[]
```

List Notification Queue Recipients

The pending recipients behind one queue row, with each one's next send.  ``target_workspace_id`` is the workspace being expanded; ``workspace_id`` stays the caller's own context, as on every sibling route.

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


$apiInstance = new FlowHunt\Api\NotificationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$target_workspace_id = 'target_workspace_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->listNotificationQueueRecipients($target_workspace_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NotificationsApi->listNotificationQueueRecipients: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **target_workspace_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\QueueRecipientResponse[]**](../Model/QueueRecipientResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSequenceSteps()`

```php
listSequenceSteps($workspace_id): \FlowHunt\Model\SequenceStepResponse[]
```

List Sequence Steps

The sign-up sequence, earliest day first.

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


$apiInstance = new FlowHunt\Api\NotificationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->listSequenceSteps($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NotificationsApi->listSequenceSteps: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\SequenceStepResponse[]**](../Model/SequenceStepResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `previewNotificationEmail()`

```php
previewNotificationEmail($workspace_id, $marketing_audience_request): \FlowHunt\Model\EmailPreviewResponse
```

Preview Notification Email

Render the email a target would receive right now, without sending it.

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


$apiInstance = new FlowHunt\Api\NotificationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$marketing_audience_request = new \FlowHunt\Model\MarketingAudienceRequest(); // \FlowHunt\Model\MarketingAudienceRequest

try {
    $result = $apiInstance->previewNotificationEmail($workspace_id, $marketing_audience_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NotificationsApi->previewNotificationEmail: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **marketing_audience_request** | [**\FlowHunt\Model\MarketingAudienceRequest**](../Model/MarketingAudienceRequest.md)|  | |

### Return type

[**\FlowHunt\Model\EmailPreviewResponse**](../Model/EmailPreviewResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `renderCampaignDraft()`

```php
renderCampaignDraft($workspace_id, $campaign_render_request): \FlowHunt\Model\CampaignRenderResponse
```

Render Campaign Draft

Render an unqueued draft. Nothing is queued, sent or stored.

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


$apiInstance = new FlowHunt\Api\NotificationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$campaign_render_request = new \FlowHunt\Model\CampaignRenderRequest(); // \FlowHunt\Model\CampaignRenderRequest

try {
    $result = $apiInstance->renderCampaignDraft($workspace_id, $campaign_render_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NotificationsApi->renderCampaignDraft: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **campaign_render_request** | [**\FlowHunt\Model\CampaignRenderRequest**](../Model/CampaignRenderRequest.md)|  | |

### Return type

[**\FlowHunt\Model\CampaignRenderResponse**](../Model/CampaignRenderResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `renderNotificationDeliveryHistoryEmail()`

```php
renderNotificationDeliveryHistoryEmail($delivery_id, $workspace_id): \FlowHunt\Model\EmailPreviewResponse
```

Render Notification Delivery History Email

Rebuild exactly the email one past delivery sent, for the console.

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


$apiInstance = new FlowHunt\Api\NotificationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$delivery_id = 'delivery_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->renderNotificationDeliveryHistoryEmail($delivery_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NotificationsApi->renderNotificationDeliveryHistoryEmail: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **delivery_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\EmailPreviewResponse**](../Model/EmailPreviewResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchUsersForMarketing()`

```php
searchUsersForMarketing($workspace_id, $term): \FlowHunt\Model\UserSearchResultResponse[]
```

Search Users For Marketing

Typeahead over users, by email or name. Admin-gated: exposes emails.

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


$apiInstance = new FlowHunt\Api\NotificationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$term = ''; // string

try {
    $result = $apiInstance->searchUsersForMarketing($workspace_id, $term);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NotificationsApi->searchUsersForMarketing: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **term** | **string**|  | [optional] [default to &#39;&#39;] |

### Return type

[**\FlowHunt\Model\UserSearchResultResponse[]**](../Model/UserSearchResultResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchWorkspacesForMarketing()`

```php
searchWorkspacesForMarketing($workspace_id, $term): \FlowHunt\Model\WorkspaceOptionResponse[]
```

Search Workspaces For Marketing

Typeahead over workspaces, by name or owner email.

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


$apiInstance = new FlowHunt\Api\NotificationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$term = ''; // string

try {
    $result = $apiInstance->searchWorkspacesForMarketing($workspace_id, $term);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NotificationsApi->searchWorkspacesForMarketing: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **term** | **string**|  | [optional] [default to &#39;&#39;] |

### Return type

[**\FlowHunt\Model\WorkspaceOptionResponse[]**](../Model/WorkspaceOptionResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `sendMarketingTestEmail()`

```php
sendMarketingTestEmail($workspace_id, $marketing_test_send_request)
```

Send Marketing Test Email

Email a composed message to one test address and nobody else.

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


$apiInstance = new FlowHunt\Api\NotificationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$marketing_test_send_request = new \FlowHunt\Model\MarketingTestSendRequest(); // \FlowHunt\Model\MarketingTestSendRequest

try {
    $apiInstance->sendMarketingTestEmail($workspace_id, $marketing_test_send_request);
} catch (Exception $e) {
    echo 'Exception when calling NotificationsApi->sendMarketingTestEmail: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **marketing_test_send_request** | [**\FlowHunt\Model\MarketingTestSendRequest**](../Model/MarketingTestSendRequest.md)|  | |

### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `summarizeNotificationQueue()`

```php
summarizeNotificationQueue($workspace_id, $search): \FlowHunt\Model\WorkspaceQueueSummaryResponse[]
```

Summarize Notification Queue

The queue grouped by workspace, searchable by name or owner email.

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


$apiInstance = new FlowHunt\Api\NotificationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$search = 'search_example'; // string

try {
    $result = $apiInstance->summarizeNotificationQueue($workspace_id, $search);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NotificationsApi->summarizeNotificationQueue: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **search** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\WorkspaceQueueSummaryResponse[]**](../Model/WorkspaceQueueSummaryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSequenceStep()`

```php
updateSequenceStep($step_id, $workspace_id, $sequence_step_request): \FlowHunt\Model\SequenceStepResponse
```

Update Sequence Step

Change the day or content of one sign-up sequence email.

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


$apiInstance = new FlowHunt\Api\NotificationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$step_id = 'step_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$sequence_step_request = new \FlowHunt\Model\SequenceStepRequest(); // \FlowHunt\Model\SequenceStepRequest

try {
    $result = $apiInstance->updateSequenceStep($step_id, $workspace_id, $sequence_step_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NotificationsApi->updateSequenceStep: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **step_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **sequence_step_request** | [**\FlowHunt\Model\SequenceStepRequest**](../Model/SequenceStepRequest.md)|  | |

### Return type

[**\FlowHunt\Model\SequenceStepResponse**](../Model/SequenceStepResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
