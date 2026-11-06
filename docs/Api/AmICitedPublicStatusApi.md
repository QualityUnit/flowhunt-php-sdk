# FlowHunt\AmICitedPublicStatusApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**confirmStatusPageSubscription()**](AmICitedPublicStatusApi.md#confirmStatusPageSubscription) | **GET** /v2/public/amicited/status/confirm/{confirm_token} | Confirm Status Page Subscription |
| [**getPublicStatusPage()**](AmICitedPublicStatusApi.md#getPublicStatusPage) | **GET** /v2/public/amicited/status/{slug} | Get Public Status Page |
| [**subscribePublicStatusPage()**](AmICitedPublicStatusApi.md#subscribePublicStatusPage) | **POST** /v2/public/amicited/status/{slug}/subscribe | Subscribe Public Status Page |
| [**unsubscribeStatusPageConfirm()**](AmICitedPublicStatusApi.md#unsubscribeStatusPageConfirm) | **GET** /v2/public/amicited/status/unsubscribe/{unsubscribe_token} | Unsubscribe Status Page Confirm |
| [**unsubscribeStatusPageSubscription()**](AmICitedPublicStatusApi.md#unsubscribeStatusPageSubscription) | **POST** /v2/public/amicited/status/unsubscribe/{unsubscribe_token} | Unsubscribe Status Page Subscription |


## `confirmStatusPageSubscription()`

```php
confirmStatusPageSubscription($confirm_token): string
```

Confirm Status Page Subscription

Confirm an email subscription from the email link.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedPublicStatusApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$confirm_token = 'confirm_token_example'; // string

try {
    $result = $apiInstance->confirmStatusPageSubscription($confirm_token);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPublicStatusApi->confirmStatusPageSubscription: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **confirm_token** | **string**|  | |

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

## `getPublicStatusPage()`

```php
getPublicStatusPage($slug): \FlowHunt\Model\PublicStatusPageResponse
```

Get Public Status Page

Return a published public status page.  Cacheable by browsers and CDNs for the same window the server caches the payload in Redis, so a spike of viewers during an outage collapses onto a few origin reads. ``stale-while-revalidate`` lets a CDN serve the last good copy while it refreshes, keeping the page up even if the origin is slow.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedPublicStatusApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$slug = 'slug_example'; // string

try {
    $result = $apiInstance->getPublicStatusPage($slug);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPublicStatusApi->getPublicStatusPage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **slug** | **string**|  | |

### Return type

[**\FlowHunt\Model\PublicStatusPageResponse**](../Model/PublicStatusPageResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `subscribePublicStatusPage()`

```php
subscribePublicStatusPage($slug, $public_status_subscribe_request): \FlowHunt\Model\PublicStatusSubscribeResponse
```

Subscribe Public Status Page

Subscribe an email to status-page incident updates.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedPublicStatusApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$slug = 'slug_example'; // string
$public_status_subscribe_request = new \FlowHunt\Model\PublicStatusSubscribeRequest(); // \FlowHunt\Model\PublicStatusSubscribeRequest

try {
    $result = $apiInstance->subscribePublicStatusPage($slug, $public_status_subscribe_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPublicStatusApi->subscribePublicStatusPage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **slug** | **string**|  | |
| **public_status_subscribe_request** | [**\FlowHunt\Model\PublicStatusSubscribeRequest**](../Model/PublicStatusSubscribeRequest.md)|  | |

### Return type

[**\FlowHunt\Model\PublicStatusSubscribeResponse**](../Model/PublicStatusSubscribeResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `unsubscribeStatusPageConfirm()`

```php
unsubscribeStatusPageConfirm($unsubscribe_token): string
```

Unsubscribe Status Page Confirm

Render a one-click confirm form for the email footer link.  GET must not mutate: email-client and security link prefetchers (Outlook Safe Links, antivirus scanners) fetch footer links on delivery, so a destructive GET would silently unsubscribe confirmed users. The actual delete happens on the POST below, which prefetchers never issue.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedPublicStatusApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$unsubscribe_token = 'unsubscribe_token_example'; // string

try {
    $result = $apiInstance->unsubscribeStatusPageConfirm($unsubscribe_token);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPublicStatusApi->unsubscribeStatusPageConfirm: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **unsubscribe_token** | **string**|  | |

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

## `unsubscribeStatusPageSubscription()`

```php
unsubscribeStatusPageSubscription($unsubscribe_token): string
```

Unsubscribe Status Page Subscription

Delete the subscription (invoked by the confirm form's POST).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedPublicStatusApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$unsubscribe_token = 'unsubscribe_token_example'; // string

try {
    $result = $apiInstance->unsubscribeStatusPageSubscription($unsubscribe_token);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPublicStatusApi->unsubscribeStatusPageSubscription: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **unsubscribe_token** | **string**|  | |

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
