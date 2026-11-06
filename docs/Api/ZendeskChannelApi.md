# FlowHunt\ZendeskChannelApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**messagingWebhook()**](ZendeskChannelApi.md#messagingWebhook) | **POST** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook |
| [**messagingWebhookHead()**](ZendeskChannelApi.md#messagingWebhookHead) | **HEAD** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook Head |


## `messagingWebhook()`

```php
messagingWebhook(): mixed
```

Messaging Webhook

Zendesk Sunshine Conversations (Messaging API) webhook endpoint.  Receives webhook events from the Sunshine Conversations API: - conversation:message -- agent replies to escalated conversations - switchboard:passControl -- control handed back to our bot - switchboard:releaseControl -- agent releases control  Agent messages are routed back to the originating FlowHunt session via the ZendeskAgentReply trigger.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\ZendeskChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->messagingWebhook();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ZendeskChannelApi->messagingWebhook: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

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

## `messagingWebhookHead()`

```php
messagingWebhookHead(): mixed
```

Messaging Webhook Head

Health check endpoint for Zendesk webhook registration.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\ZendeskChannelApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->messagingWebhookHead();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ZendeskChannelApi->messagingWebhookHead: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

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
