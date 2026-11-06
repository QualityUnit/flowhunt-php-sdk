# FlowHunt\AmICitedAccessibilityReviewApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**checkA11yReviewPage()**](AmICitedAccessibilityReviewApi.md#checkA11yReviewPage) | **POST** /v2/amicited/domains/{domain_id}/a11y-review/check | Check A11Y Review Page |
| [**getA11yReviewPage()**](AmICitedAccessibilityReviewApi.md#getA11yReviewPage) | **GET** /v2/amicited/domains/{domain_id}/a11y-review/page | Get A11Y Review Page |
| [**listA11yReviews()**](AmICitedAccessibilityReviewApi.md#listA11yReviews) | **GET** /v2/amicited/domains/{domain_id}/a11y-review/pages | List A11Y Reviews |
| [**scheduleA11yReview()**](AmICitedAccessibilityReviewApi.md#scheduleA11yReview) | **POST** /v2/amicited/domains/{domain_id}/a11y-review/schedule | Schedule A11Y Review |


## `checkA11yReviewPage()`

```php
checkA11yReviewPage($domain_id, $workspace_id, $url): \FlowHunt\Model\A11yReviewReportResponse
```

Check A11Y Review Page

Fetch + validate the accessibility tree of ``url`` now, and return it.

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


$apiInstance = new FlowHunt\Api\AmICitedAccessibilityReviewApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$url = 'url_example'; // string | Page URL to (re-)review now

try {
    $result = $apiInstance->checkA11yReviewPage($domain_id, $workspace_id, $url);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAccessibilityReviewApi->checkA11yReviewPage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **url** | **string**| Page URL to (re-)review now | |

### Return type

[**\FlowHunt\Model\A11yReviewReportResponse**](../Model/A11yReviewReportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getA11yReviewPage()`

```php
getA11yReviewPage($domain_id, $workspace_id, $url): \FlowHunt\Model\A11yReviewReportResponse
```

Get A11Y Review Page

Return the accessibility review for a page (homepage by default).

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


$apiInstance = new FlowHunt\Api\AmICitedAccessibilityReviewApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$url = 'url_example'; // string | Page to review; defaults to the domain homepage

try {
    $result = $apiInstance->getA11yReviewPage($domain_id, $workspace_id, $url);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAccessibilityReviewApi->getA11yReviewPage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **url** | **string**| Page to review; defaults to the domain homepage | [optional] |

### Return type

[**\FlowHunt\Model\A11yReviewReportResponse**](../Model/A11yReviewReportResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listA11yReviews()`

```php
listA11yReviews($domain_id, $workspace_id): \FlowHunt\Model\A11yReviewListResponse
```

List A11Y Reviews

Return every stored accessibility review for the domain's host.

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


$apiInstance = new FlowHunt\Api\AmICitedAccessibilityReviewApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->listA11yReviews($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAccessibilityReviewApi->listA11yReviews: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\A11yReviewListResponse**](../Model/A11yReviewListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `scheduleA11yReview()`

```php
scheduleA11yReview($domain_id, $workspace_id, $url): \FlowHunt\Model\A11yReviewScheduleResponse
```

Schedule A11Y Review

Schedule an async (singleton) accessibility re-check of a page.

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


$apiInstance = new FlowHunt\Api\AmICitedAccessibilityReviewApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$url = 'url_example'; // string | Page to re-check; defaults to the domain homepage

try {
    $result = $apiInstance->scheduleA11yReview($domain_id, $workspace_id, $url);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAccessibilityReviewApi->scheduleA11yReview: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **url** | **string**| Page to re-check; defaults to the domain homepage | [optional] |

### Return type

[**\FlowHunt\Model\A11yReviewScheduleResponse**](../Model/A11yReviewScheduleResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
