# FlowHunt\ShopifyApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**contentUpdated()**](ShopifyApi.md#contentUpdated) | **POST** /v2/integrations/shopify/webhooks/content | Content Updated |
| [**customerDataRequest()**](ShopifyApi.md#customerDataRequest) | **POST** /v2/integrations/shopify/webhooks/customers/data_request | Customer Data Request |
| [**customerRedact()**](ShopifyApi.md#customerRedact) | **POST** /v2/integrations/shopify/webhooks/customers/redact | Customer Redact |
| [**getShopify()**](ShopifyApi.md#getShopify) | **GET** /v2/integrations/shopify/ | Get Shopify |
| [**shopRedact()**](ShopifyApi.md#shopRedact) | **POST** /v2/integrations/shopify/webhooks/shop/redact | Shop Redact |


## `contentUpdated()`

```php
contentUpdated($content_update_payload, $x_shopify_topic, $x_shopify_shop_domain, $x_shopify_hmac_sha256): mixed
```

Content Updated

Queue a re-apply for a product, collection, page or article that changed.  An unknown topic is acknowledged and dropped rather than refused, so a subscription added on the Shopify side ahead of a deploy does not pile up retries.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\ShopifyApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$content_update_payload = new \FlowHunt\Model\ContentUpdatePayload(); // \FlowHunt\Model\ContentUpdatePayload
$x_shopify_topic = ''; // string
$x_shopify_shop_domain = ''; // string
$x_shopify_hmac_sha256 = 'x_shopify_hmac_sha256_example'; // string

try {
    $result = $apiInstance->contentUpdated($content_update_payload, $x_shopify_topic, $x_shopify_shop_domain, $x_shopify_hmac_sha256);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ShopifyApi->contentUpdated: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **content_update_payload** | [**\FlowHunt\Model\ContentUpdatePayload**](../Model/ContentUpdatePayload.md)|  | |
| **x_shopify_topic** | **string**|  | [optional] [default to &#39;&#39;] |
| **x_shopify_shop_domain** | **string**|  | [optional] [default to &#39;&#39;] |
| **x_shopify_hmac_sha256** | **string**|  | [optional] |

### Return type

**mixed**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `customerDataRequest()`

```php
customerDataRequest($customer_data_request_payload, $x_shopify_hmac_sha256): mixed
```

Customer Data Request

Handle a ``customers/data_request`` webhook from Shopify.  Called when a shopper asks the store owner for the data an app holds on them.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\ShopifyApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$customer_data_request_payload = new \FlowHunt\Model\CustomerDataRequestPayload(); // \FlowHunt\Model\CustomerDataRequestPayload
$x_shopify_hmac_sha256 = 'x_shopify_hmac_sha256_example'; // string

try {
    $result = $apiInstance->customerDataRequest($customer_data_request_payload, $x_shopify_hmac_sha256);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ShopifyApi->customerDataRequest: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **customer_data_request_payload** | [**\FlowHunt\Model\CustomerDataRequestPayload**](../Model/CustomerDataRequestPayload.md)|  | |
| **x_shopify_hmac_sha256** | **string**|  | [optional] |

### Return type

**mixed**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `customerRedact()`

```php
customerRedact($customer_redact_payload, $x_shopify_hmac_sha256): mixed
```

Customer Redact

Handle a ``customers/redact`` webhook from Shopify.  Called when a shopper asks for their data to be erased.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\ShopifyApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$customer_redact_payload = new \FlowHunt\Model\CustomerRedactPayload(); // \FlowHunt\Model\CustomerRedactPayload
$x_shopify_hmac_sha256 = 'x_shopify_hmac_sha256_example'; // string

try {
    $result = $apiInstance->customerRedact($customer_redact_payload, $x_shopify_hmac_sha256);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ShopifyApi->customerRedact: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **customer_redact_payload** | [**\FlowHunt\Model\CustomerRedactPayload**](../Model/CustomerRedactPayload.md)|  | |
| **x_shopify_hmac_sha256** | **string**|  | [optional] |

### Return type

**mixed**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getShopify()`

```php
getShopify($workspace_id): \FlowHunt\Model\ShopifyIntegrationResponse
```

Get Shopify

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\ShopifyApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getShopify($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ShopifyApi->getShopify: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\ShopifyIntegrationResponse**](../Model/ShopifyIntegrationResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `shopRedact()`

```php
shopRedact($shop_redact_payload, $x_shopify_hmac_sha256): mixed
```

Shop Redact

Handle a ``shop/redact`` webhook from Shopify.  Sent 48 hours after a store owner uninstalls the app.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\ShopifyApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$shop_redact_payload = new \FlowHunt\Model\ShopRedactPayload(); // \FlowHunt\Model\ShopRedactPayload
$x_shopify_hmac_sha256 = 'x_shopify_hmac_sha256_example'; // string

try {
    $result = $apiInstance->shopRedact($shop_redact_payload, $x_shopify_hmac_sha256);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ShopifyApi->shopRedact: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **shop_redact_payload** | [**\FlowHunt\Model\ShopRedactPayload**](../Model/ShopRedactPayload.md)|  | |
| **x_shopify_hmac_sha256** | **string**|  | [optional] |

### Return type

**mixed**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
