# FlowHunt\AmICitedArticlesApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**deleteAmicitedArticle()**](AmICitedArticlesApi.md#deleteAmicitedArticle) | **DELETE** /v2/amicited/articles/{article_id} | Delete Amicited Article |
| [**exportAmicitedArticle()**](AmICitedArticlesApi.md#exportAmicitedArticle) | **GET** /v2/amicited/articles/{article_id}/export | Export Amicited Article |
| [**generateAmicitedArticle()**](AmICitedArticlesApi.md#generateAmicitedArticle) | **POST** /v2/amicited/articles/generate | Generate Amicited Article |
| [**getAmicitedArticle()**](AmICitedArticlesApi.md#getAmicitedArticle) | **GET** /v2/amicited/articles/{article_id} | Get Amicited Article |
| [**listAmicitedArticlePrompts()**](AmICitedArticlesApi.md#listAmicitedArticlePrompts) | **GET** /v2/amicited/articles/{article_id}/prompts | List Amicited Article Prompts |
| [**listAmicitedArticles()**](AmICitedArticlesApi.md#listAmicitedArticles) | **GET** /v2/amicited/articles | List Amicited Articles |
| [**retryAmicitedArticle()**](AmICitedArticlesApi.md#retryAmicitedArticle) | **POST** /v2/amicited/articles/{article_id}/retry | Retry Amicited Article |
| [**setAmicitedArticlePublicShare()**](AmICitedArticlesApi.md#setAmicitedArticlePublicShare) | **PATCH** /v2/amicited/articles/{article_id}/public-share | Set Amicited Article Public Share |
| [**updateAmicitedArticle()**](AmICitedArticlesApi.md#updateAmicitedArticle) | **PATCH** /v2/amicited/articles/{article_id} | Update Amicited Article |


## `deleteAmicitedArticle()`

```php
deleteAmicitedArticle($article_id, $workspace_id, $domain_id): \FlowHunt\Model\Completed
```

Delete Amicited Article

Delete an AmICited article.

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


$apiInstance = new FlowHunt\Api\AmICitedArticlesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$article_id = 'article_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string

try {
    $result = $apiInstance->deleteAmicitedArticle($article_id, $workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedArticlesApi->deleteAmicitedArticle: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **article_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |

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

## `exportAmicitedArticle()`

```php
exportAmicitedArticle($article_id, $workspace_id, $domain_id, $format)
```

Export Amicited Article

Download the article rendered as Markdown, HTML, PDF, or DOCX.  The rendered bytes are returned in full (already materialized in memory) with an ``attachment`` ``Content-Disposition`` so browsers save the file. Non-ASCII filenames use RFC 5987 ``filename*``; the ASCII ``filename`` fallback for older clients keeps the extension and degrades to ``article.<ext>`` when the title transliterates to nothing.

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


$apiInstance = new FlowHunt\Api\AmICitedArticlesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$article_id = 'article_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$format = new \FlowHunt\Model\\FlowHunt\Model\ArticleExportFormat(); // \FlowHunt\Model\ArticleExportFormat | Export format: markdown, html, pdf, or doc

try {
    $apiInstance->exportAmicitedArticle($article_id, $workspace_id, $domain_id, $format);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedArticlesApi->exportAmicitedArticle: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **article_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **format** | [**\FlowHunt\Model\ArticleExportFormat**](../Model/.md)| Export format: markdown, html, pdf, or doc | |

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

## `generateAmicitedArticle()`

```php
generateAmicitedArticle($workspace_id, $am_i_cited_article_generate_request): \FlowHunt\Model\AmICitedArticleResponse
```

Generate Amicited Article

Generate an AmICited article from a domain's tracked prompts.  Persists the article in the ``generating`` status with a snapshot of the generation settings and enqueues the background generation task; the draft body is filled in asynchronously, so the record is returned immediately and is queryable via ``GET`` while it drafts.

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


$apiInstance = new FlowHunt\Api\AmICitedArticlesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_article_generate_request = new \FlowHunt\Model\AmICitedArticleGenerateRequest(); // \FlowHunt\Model\AmICitedArticleGenerateRequest

try {
    $result = $apiInstance->generateAmicitedArticle($workspace_id, $am_i_cited_article_generate_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedArticlesApi->generateAmicitedArticle: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **am_i_cited_article_generate_request** | [**\FlowHunt\Model\AmICitedArticleGenerateRequest**](../Model/AmICitedArticleGenerateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedArticleResponse**](../Model/AmICitedArticleResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAmicitedArticle()`

```php
getAmicitedArticle($article_id, $workspace_id, $domain_id): \FlowHunt\Model\AmICitedArticleResponse
```

Get Amicited Article

Get a single AmICited article by ID, including its Markdown body.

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


$apiInstance = new FlowHunt\Api\AmICitedArticlesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$article_id = 'article_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string

try {
    $result = $apiInstance->getAmicitedArticle($article_id, $workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedArticlesApi->getAmicitedArticle: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **article_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\AmICitedArticleResponse**](../Model/AmICitedArticleResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAmicitedArticlePrompts()`

```php
listAmicitedArticlePrompts($article_id, $workspace_id, $domain_id): \FlowHunt\Model\AmICitedArticlePromptsResponse
```

List Amicited Article Prompts

Return the tracked prompts an article was generated from (issue #6738).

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


$apiInstance = new FlowHunt\Api\AmICitedArticlesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$article_id = 'article_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string

try {
    $result = $apiInstance->listAmicitedArticlePrompts($article_id, $workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedArticlesApi->listAmicitedArticlePrompts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **article_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\AmICitedArticlePromptsResponse**](../Model/AmICitedArticlePromptsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAmicitedArticles()`

```php
listAmicitedArticles($workspace_id, $domain_id, $tag_id, $search, $limit, $offset): \FlowHunt\Model\AmICitedArticleListResponse
```

List Amicited Articles

List the workspace's AmICited articles for a domain.  The response also carries ``monthly_count`` — the number of articles created this month in the workspace — for the dashboard's usage indicator. Pass ``tag_id`` to filter by a single workspace tag (category), and ``search`` to match words in the title.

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


$apiInstance = new FlowHunt\Api\AmICitedArticlesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string | AmICited domain ID
$tag_id = 'tag_id_example'; // string | Optional tag filter
$search = 'search_example'; // string | Case-insensitive substring of the title
$limit = 50; // int
$offset = 0; // int

try {
    $result = $apiInstance->listAmicitedArticles($workspace_id, $domain_id, $tag_id, $search, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedArticlesApi->listAmicitedArticles: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**| AmICited domain ID | |
| **tag_id** | **string**| Optional tag filter | [optional] |
| **search** | **string**| Case-insensitive substring of the title | [optional] |
| **limit** | **int**|  | [optional] [default to 50] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\FlowHunt\Model\AmICitedArticleListResponse**](../Model/AmICitedArticleListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `retryAmicitedArticle()`

```php
retryAmicitedArticle($article_id, $workspace_id, $domain_id): \FlowHunt\Model\AmICitedArticleResponse
```

Retry Amicited Article

Reset a failed article to ``generating`` and re-enqueue generation.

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


$apiInstance = new FlowHunt\Api\AmICitedArticlesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$article_id = 'article_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string

try {
    $result = $apiInstance->retryAmicitedArticle($article_id, $workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedArticlesApi->retryAmicitedArticle: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **article_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\AmICitedArticleResponse**](../Model/AmICitedArticleResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setAmicitedArticlePublicShare()`

```php
setAmicitedArticlePublicShare($article_id, $workspace_id, $domain_id, $am_i_cited_article_public_share_request): \FlowHunt\Model\AmICitedArticleResponse
```

Set Amicited Article Public Share

Grant or revoke public-share consent for an article.  On grant, an unguessable ``public_share_id`` is minted (if not already set) so the article is publicly readable at the public URL. On revoke, the token is cleared and the public URL immediately stops resolving.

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


$apiInstance = new FlowHunt\Api\AmICitedArticlesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$article_id = 'article_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$am_i_cited_article_public_share_request = new \FlowHunt\Model\AmICitedArticlePublicShareRequest(); // \FlowHunt\Model\AmICitedArticlePublicShareRequest

try {
    $result = $apiInstance->setAmicitedArticlePublicShare($article_id, $workspace_id, $domain_id, $am_i_cited_article_public_share_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedArticlesApi->setAmicitedArticlePublicShare: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **article_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **am_i_cited_article_public_share_request** | [**\FlowHunt\Model\AmICitedArticlePublicShareRequest**](../Model/AmICitedArticlePublicShareRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedArticleResponse**](../Model/AmICitedArticleResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateAmicitedArticle()`

```php
updateAmicitedArticle($article_id, $workspace_id, $domain_id, $am_i_cited_article_update_request): \FlowHunt\Model\AmICitedArticleResponse
```

Update Amicited Article

Apply an editor save to an AmICited article.  Only the provided fields (title / Markdown body / SEO meta / lifecycle status) are changed; the body is written to S3 server-side.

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


$apiInstance = new FlowHunt\Api\AmICitedArticlesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$article_id = 'article_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$am_i_cited_article_update_request = new \FlowHunt\Model\AmICitedArticleUpdateRequest(); // \FlowHunt\Model\AmICitedArticleUpdateRequest

try {
    $result = $apiInstance->updateAmicitedArticle($article_id, $workspace_id, $domain_id, $am_i_cited_article_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedArticlesApi->updateAmicitedArticle: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **article_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **am_i_cited_article_update_request** | [**\FlowHunt\Model\AmICitedArticleUpdateRequest**](../Model/AmICitedArticleUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedArticleResponse**](../Model/AmICitedArticleResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
