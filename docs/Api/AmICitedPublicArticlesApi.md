# FlowHunt\AmICitedPublicArticlesApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAmicitedPublicArticle()**](AmICitedPublicArticlesApi.md#getAmicitedPublicArticle) | **GET** /v2/amicited/public-articles/{public_share_id} | Get Amicited Public Article |


## `getAmicitedPublicArticle()`

```php
getAmicitedPublicArticle($public_share_id, $format): \FlowHunt\Model\AmICitedPublicArticleResponse
```

Get Amicited Public Article

Public, unauthenticated read of a shared article.  The opaque ``public_share_id`` is the sole trust boundary. If it does not match a shared article, the response is a ``302`` to the FlowHunt marketing site (per the spec on issue #6584). With ``?format=markdown`` the response is the raw Markdown body as ``text/markdown``; otherwise a JSON view is returned.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\AmICitedPublicArticlesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$public_share_id = 'public_share_id_example'; // string
$format = ''; // string | Optional response format — 'markdown' returns the raw Markdown body as text/markdown; 'html' returns the rendered, sanitized body as a text/html fragment; otherwise JSON is returned.

try {
    $result = $apiInstance->getAmicitedPublicArticle($public_share_id, $format);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPublicArticlesApi->getAmicitedPublicArticle: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **public_share_id** | **string**|  | |
| **format** | **string**| Optional response format — &#39;markdown&#39; returns the raw Markdown body as text/markdown; &#39;html&#39; returns the rendered, sanitized body as a text/html fragment; otherwise JSON is returned. | [optional] [default to &#39;&#39;] |

### Return type

[**\FlowHunt\Model\AmICitedPublicArticleResponse**](../Model/AmICitedPublicArticleResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `text/markdown`, `text/html`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
