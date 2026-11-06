# FlowHunt\AmICitedSourcesApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**listAmicitedSources()**](AmICitedSourcesApi.md#listAmicitedSources) | **GET** /v2/amicited/sources | List Amicited Sources |
| [**listTopCitedDomains()**](AmICitedSourcesApi.md#listTopCitedDomains) | **GET** /v2/amicited/sources/top-domains | List Top Cited Domains |
| [**searchCitedHosts()**](AmICitedSourcesApi.md#searchCitedHosts) | **GET** /v2/amicited/sources/hosts | Search Cited Hosts |


## `listAmicitedSources()`

```php
listAmicitedSources($workspace_id, $domain_id, $prompt_id, $limit, $offset, $url_path, $domain_name): \FlowHunt\Model\AmICitedSourceListResponse
```

List Amicited Sources

List the workspace's AmICited sources, optionally searching them.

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


$apiInstance = new FlowHunt\Api\AmICitedSourcesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Filter by AmICited domain
$prompt_id = 'prompt_id_example'; // string | Filter by prompt
$limit = 100; // int
$offset = 0; // int
$url_path = 'url_path_example'; // string | Search for citations whose URL path starts with this prefix, e.g. '/blog/'. Requires domain_id. A leading slash is optional.
$domain_name = 'domain_name_example'; // string | Filter to citations of this host, e.g. 'example.com'. Requires domain_id. A full URL or a 'www.' host is normalized to the host.

try {
    $result = $apiInstance->listAmicitedSources($workspace_id, $domain_id, $prompt_id, $limit, $offset, $url_path, $domain_name);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSourcesApi->listAmicitedSources: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Filter by AmICited domain | [optional] |
| **prompt_id** | **string**| Filter by prompt | [optional] |
| **limit** | **int**|  | [optional] [default to 100] |
| **offset** | **int**|  | [optional] [default to 0] |
| **url_path** | **string**| Search for citations whose URL path starts with this prefix, e.g. &#39;/blog/&#39;. Requires domain_id. A leading slash is optional. | [optional] |
| **domain_name** | **string**| Filter to citations of this host, e.g. &#39;example.com&#39;. Requires domain_id. A full URL or a &#39;www.&#39; host is normalized to the host. | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedSourceListResponse**](../Model/AmICitedSourceListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listTopCitedDomains()`

```php
listTopCitedDomains($workspace_id, $domain_id, $limit): \FlowHunt\Model\AmICitedTopDomainsResponse
```

List Top Cited Domains

List the top cited domains across AmICited sources.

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


$apiInstance = new FlowHunt\Api\AmICitedSourcesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Filter by AmICited domain
$limit = 20; // int

try {
    $result = $apiInstance->listTopCitedDomains($workspace_id, $domain_id, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSourcesApi->listTopCitedDomains: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Filter by AmICited domain | [optional] |
| **limit** | **int**|  | [optional] [default to 20] |

### Return type

[**\FlowHunt\Model\AmICitedTopDomainsResponse**](../Model/AmICitedTopDomainsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchCitedHosts()`

```php
searchCitedHosts($workspace_id, $domain_id, $q, $limit): \FlowHunt\Model\AmICitedCitedHostsResponse
```

Search Cited Hosts

Find hosts cited for a domain in the last 90 days, most cited first.  Searches a cached host list rather than the warehouse, so a search box can call it on every pause in typing.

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


$apiInstance = new FlowHunt\Api\AmICitedSourcesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain the hosts were cited for
$q = 'q_example'; // string | Text a cited host must contain (case-insensitive).
$limit = 5; // int

try {
    $result = $apiInstance->searchCitedHosts($workspace_id, $domain_id, $q, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSourcesApi->searchCitedHosts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain the hosts were cited for | |
| **q** | **string**| Text a cited host must contain (case-insensitive). | |
| **limit** | **int**|  | [optional] [default to 5] |

### Return type

[**\FlowHunt\Model\AmICitedCitedHostsResponse**](../Model/AmICitedCitedHostsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
