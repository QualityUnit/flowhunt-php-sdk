# FlowHunt\EmailMarketingApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**confirmMarketingUnsubscribe()**](EmailMarketingApi.md#confirmMarketingUnsubscribe) | **GET** /v2/public/email-marketing/unsubscribe/{token} | Confirm Marketing Unsubscribe |
| [**getMarketingConsent()**](EmailMarketingApi.md#getMarketingConsent) | **GET** /v2/email-marketing/consent | Get Marketing Consent |
| [**importContactList()**](EmailMarketingApi.md#importContactList) | **POST** /v2/email-marketing/lists | Import Contact List |
| [**importMarketingOptOuts()**](EmailMarketingApi.md#importMarketingOptOuts) | **POST** /v2/email-marketing/opt-outs | Import Marketing Opt Outs |
| [**launchSend()**](EmailMarketingApi.md#launchSend) | **POST** /v2/email-marketing/sends | Launch Send |
| [**listContactLists()**](EmailMarketingApi.md#listContactLists) | **GET** /v2/email-marketing/lists | List Contact Lists |
| [**listSendDeliveries()**](EmailMarketingApi.md#listSendDeliveries) | **GET** /v2/email-marketing/sends/{send_id}/deliveries | List Send Deliveries |
| [**listSends()**](EmailMarketingApi.md#listSends) | **GET** /v2/email-marketing/sends | List Sends |
| [**previewSendAudience()**](EmailMarketingApi.md#previewSendAudience) | **POST** /v2/email-marketing/sends/preview | Preview Send Audience |
| [**setMarketingConsent()**](EmailMarketingApi.md#setMarketingConsent) | **PUT** /v2/email-marketing/consent | Set Marketing Consent |
| [**unsubscribeMarketing()**](EmailMarketingApi.md#unsubscribeMarketing) | **POST** /v2/public/email-marketing/unsubscribe/{token} | Unsubscribe Marketing |


## `confirmMarketingUnsubscribe()`

```php
confirmMarketingUnsubscribe($token): string
```

Confirm Marketing Unsubscribe

Render the confirm form; GET never unsubscribes.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\EmailMarketingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$token = 'token_example'; // string

try {
    $result = $apiInstance->confirmMarketingUnsubscribe($token);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmailMarketingApi->confirmMarketingUnsubscribe: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **token** | **string**|  | |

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

## `getMarketingConsent()`

```php
getMarketingConsent(): \FlowHunt\Model\MarketingConsentResponse
```

Get Marketing Consent

Whether the caller receives FlowHunt marketing email.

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


$apiInstance = new FlowHunt\Api\EmailMarketingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getMarketingConsent();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmailMarketingApi->getMarketingConsent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\FlowHunt\Model\MarketingConsentResponse**](../Model/MarketingConsentResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `importContactList()`

```php
importContactList($workspace_id, $contact_list_import_request): \FlowHunt\Model\ContactListImportResponse
```

Import Contact List

Store pasted or uploaded addresses as a new named contact list.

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


$apiInstance = new FlowHunt\Api\EmailMarketingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$contact_list_import_request = new \FlowHunt\Model\ContactListImportRequest(); // \FlowHunt\Model\ContactListImportRequest

try {
    $result = $apiInstance->importContactList($workspace_id, $contact_list_import_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmailMarketingApi->importContactList: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **contact_list_import_request** | [**\FlowHunt\Model\ContactListImportRequest**](../Model/ContactListImportRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ContactListImportResponse**](../Model/ContactListImportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `importMarketingOptOuts()`

```php
importMarketingOptOuts($workspace_id, $address_list_request): \FlowHunt\Model\OptOutImportResponse
```

Import Marketing Opt Outs

Mark pasted addresses as unsubscribed from this workspace's marketing.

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


$apiInstance = new FlowHunt\Api\EmailMarketingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$address_list_request = new \FlowHunt\Model\AddressListRequest(); // \FlowHunt\Model\AddressListRequest

try {
    $result = $apiInstance->importMarketingOptOuts($workspace_id, $address_list_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmailMarketingApi->importMarketingOptOuts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **address_list_request** | [**\FlowHunt\Model\AddressListRequest**](../Model/AddressListRequest.md)|  | |

### Return type

[**\FlowHunt\Model\OptOutImportResponse**](../Model/OptOutImportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `launchSend()`

```php
launchSend($workspace_id, $send_launch_request): \FlowHunt\Model\SendLaunchResponse
```

Launch Send

Queue a send to its audience; the emails go out in the background.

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


$apiInstance = new FlowHunt\Api\EmailMarketingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$send_launch_request = new \FlowHunt\Model\SendLaunchRequest(); // \FlowHunt\Model\SendLaunchRequest

try {
    $result = $apiInstance->launchSend($workspace_id, $send_launch_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmailMarketingApi->launchSend: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **send_launch_request** | [**\FlowHunt\Model\SendLaunchRequest**](../Model/SendLaunchRequest.md)|  | |

### Return type

[**\FlowHunt\Model\SendLaunchResponse**](../Model/SendLaunchResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listContactLists()`

```php
listContactLists($workspace_id): \FlowHunt\Model\ContactListResponse[]
```

List Contact Lists

Every contact list of the workspace, newest first.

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


$apiInstance = new FlowHunt\Api\EmailMarketingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->listContactLists($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmailMarketingApi->listContactLists: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\ContactListResponse[]**](../Model/ContactListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSendDeliveries()`

```php
listSendDeliveries($send_id, $workspace_id): \FlowHunt\Model\SendDeliveryResponse[]
```

List Send Deliveries

One send's recipients and how each email ended.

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


$apiInstance = new FlowHunt\Api\EmailMarketingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$send_id = 'send_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->listSendDeliveries($send_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmailMarketingApi->listSendDeliveries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **send_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\SendDeliveryResponse[]**](../Model/SendDeliveryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSends()`

```php
listSends($workspace_id): \FlowHunt\Model\SendSummaryResponse[]
```

List Sends

The newest sends first, with their deliveries counted by status.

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


$apiInstance = new FlowHunt\Api\EmailMarketingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->listSends($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmailMarketingApi->listSends: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\SendSummaryResponse[]**](../Model/SendSummaryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `previewSendAudience()`

```php
previewSendAudience($workspace_id, $send_audience_preview_request): \FlowHunt\Model\SendAudienceResponse
```

Preview Send Audience

Who a send would reach and who it would leave out. Writes nothing.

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


$apiInstance = new FlowHunt\Api\EmailMarketingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$send_audience_preview_request = new \FlowHunt\Model\SendAudiencePreviewRequest(); // \FlowHunt\Model\SendAudiencePreviewRequest

try {
    $result = $apiInstance->previewSendAudience($workspace_id, $send_audience_preview_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmailMarketingApi->previewSendAudience: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **send_audience_preview_request** | [**\FlowHunt\Model\SendAudiencePreviewRequest**](../Model/SendAudiencePreviewRequest.md)|  | |

### Return type

[**\FlowHunt\Model\SendAudienceResponse**](../Model/SendAudienceResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setMarketingConsent()`

```php
setMarketingConsent($marketing_consent_request): \FlowHunt\Model\MarketingConsentResponse
```

Set Marketing Consent

Opt the caller in or out of FlowHunt marketing email.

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


$apiInstance = new FlowHunt\Api\EmailMarketingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$marketing_consent_request = new \FlowHunt\Model\MarketingConsentRequest(); // \FlowHunt\Model\MarketingConsentRequest

try {
    $result = $apiInstance->setMarketingConsent($marketing_consent_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmailMarketingApi->setMarketingConsent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **marketing_consent_request** | [**\FlowHunt\Model\MarketingConsentRequest**](../Model/MarketingConsentRequest.md)|  | |

### Return type

[**\FlowHunt\Model\MarketingConsentResponse**](../Model/MarketingConsentResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `unsubscribeMarketing()`

```php
unsubscribeMarketing($token): string
```

Unsubscribe Marketing

Unsubscribe the token's contact (confirm form or one-click POST).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\EmailMarketingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$token = 'token_example'; // string

try {
    $result = $apiInstance->unsubscribeMarketing($token);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling EmailMarketingApi->unsubscribeMarketing: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **token** | **string**|  | |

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
