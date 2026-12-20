# FlowHunt\AmICitedSitemapFreshnessApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getFreshnessChanges()**](AmICitedSitemapFreshnessApi.md#getFreshnessChanges) | **GET** /v2/amicited/domains/{domain_id}/freshness/changes | Get Freshness Changes |
| [**getFreshnessDirectories()**](AmICitedSitemapFreshnessApi.md#getFreshnessDirectories) | **GET** /v2/amicited/domains/{domain_id}/freshness/directories | Get Freshness Directories |
| [**getFreshnessHosts()**](AmICitedSitemapFreshnessApi.md#getFreshnessHosts) | **GET** /v2/amicited/domains/{domain_id}/freshness/hosts | Get Freshness Hosts |
| [**getFreshnessOrganicPositionImpact()**](AmICitedSitemapFreshnessApi.md#getFreshnessOrganicPositionImpact) | **GET** /v2/amicited/domains/{domain_id}/freshness/organic-position-impact | Get Freshness Organic Position Impact |
| [**getFreshnessPositionImpact()**](AmICitedSitemapFreshnessApi.md#getFreshnessPositionImpact) | **GET** /v2/amicited/domains/{domain_id}/freshness/position-impact | Get Freshness Position Impact |
| [**getFreshnessTimeline()**](AmICitedSitemapFreshnessApi.md#getFreshnessTimeline) | **GET** /v2/amicited/domains/{domain_id}/freshness/timeline | Get Freshness Timeline |
| [**recheckFreshnessHost()**](AmICitedSitemapFreshnessApi.md#recheckFreshnessHost) | **POST** /v2/amicited/domains/{domain_id}/freshness/recheck | Recheck Freshness Host |


## `getFreshnessChanges()`

```php
getFreshnessChanges($domain_id, $workspace_id, $host, $day, $event, $limit, $offset): \FlowHunt\Model\FreshnessChangesResponse
```

Get Freshness Changes

Return the URLs one host added or removed on one day.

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


$apiInstance = new FlowHunt\Api\AmICitedSitemapFreshnessApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$host = 'host_example'; // string | Host to drill into (must be in scope)
$day = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Calendar day (UTC) to drill into
$event = 'event_example'; // string
$limit = 100; // int
$offset = 0; // int

try {
    $result = $apiInstance->getFreshnessChanges($domain_id, $workspace_id, $host, $day, $event, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSitemapFreshnessApi->getFreshnessChanges: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **host** | **string**| Host to drill into (must be in scope) | |
| **day** | **\DateTime**| Calendar day (UTC) to drill into | |
| **event** | **string**|  | [optional] |
| **limit** | **int**|  | [optional] [default to 100] |
| **offset** | **int**|  | [optional] [default to 0] |

### Return type

[**\FlowHunt\Model\FreshnessChangesResponse**](../Model/FreshnessChangesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getFreshnessDirectories()`

```php
getFreshnessDirectories($domain_id, $workspace_id, $depth, $path): \FlowHunt\Model\FreshnessDirectoriesResponse
```

Get Freshness Directories

Return every scoped host's subdirectory breakdown at ``depth``.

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


$apiInstance = new FlowHunt\Api\AmICitedSitemapFreshnessApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$depth = 56; // int | Single path depth; omit for the whole tree (treemap)
$path = 'path_example'; // string | Narrow to one directory prefix

try {
    $result = $apiInstance->getFreshnessDirectories($domain_id, $workspace_id, $depth, $path);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSitemapFreshnessApi->getFreshnessDirectories: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **depth** | **int**| Single path depth; omit for the whole tree (treemap) | [optional] |
| **path** | **string**| Narrow to one directory prefix | [optional] |

### Return type

[**\FlowHunt\Model\FreshnessDirectoriesResponse**](../Model/FreshnessDirectoriesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getFreshnessHosts()`

```php
getFreshnessHosts($domain_id, $workspace_id, $days, $start_date, $end_date): \FlowHunt\Model\FreshnessHostsResponse
```

Get Freshness Hosts

Return the freshness-index leaderboard with our domain pinned first.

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


$apiInstance = new FlowHunt\Api\AmICitedSitemapFreshnessApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$days = 30; // int | Preset day range: one of 7, 30, 90, 365, 730; ignored when start_date and end_date are given
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day (UTC) of a custom range; needs end_date
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day (UTC) of a custom range of at most 3660 days; overrides days

try {
    $result = $apiInstance->getFreshnessHosts($domain_id, $workspace_id, $days, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSitemapFreshnessApi->getFreshnessHosts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **days** | **int**| Preset day range: one of 7, 30, 90, 365, 730; ignored when start_date and end_date are given | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day (UTC) of a custom range; needs end_date | [optional] |
| **end_date** | **\DateTime**| Last day (UTC) of a custom range of at most 3660 days; overrides days | [optional] |

### Return type

[**\FlowHunt\Model\FreshnessHostsResponse**](../Model/FreshnessHostsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getFreshnessOrganicPositionImpact()`

```php
getFreshnessOrganicPositionImpact($domain_id, $workspace_id): \FlowHunt\Model\FreshnessOrganicPositionImpactResponse
```

Get Freshness Organic Position Impact

Page age vs organic search rank for the domain's own top pages.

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


$apiInstance = new FlowHunt\Api\AmICitedSitemapFreshnessApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getFreshnessOrganicPositionImpact($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSitemapFreshnessApi->getFreshnessOrganicPositionImpact: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\FreshnessOrganicPositionImpactResponse**](../Model/FreshnessOrganicPositionImpactResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getFreshnessPositionImpact()`

```php
getFreshnessPositionImpact($domain_id, $workspace_id): \FlowHunt\Model\FreshnessPositionImpactResponse
```

Get Freshness Position Impact

Page age vs citation rank for every URL cited under this domain.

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


$apiInstance = new FlowHunt\Api\AmICitedSitemapFreshnessApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getFreshnessPositionImpact($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSitemapFreshnessApi->getFreshnessPositionImpact: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\FreshnessPositionImpactResponse**](../Model/FreshnessPositionImpactResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getFreshnessTimeline()`

```php
getFreshnessTimeline($domain_id, $workspace_id, $days, $start_date, $end_date): \FlowHunt\Model\FreshnessTimelineResponse
```

Get Freshness Timeline

Return the day-by-day sitemap churn for the domain and its competitors.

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


$apiInstance = new FlowHunt\Api\AmICitedSitemapFreshnessApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$days = 30; // int | Preset day range: one of 7, 30, 90, 365, 730; ignored when start_date and end_date are given
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day (UTC) of a custom range; needs end_date
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day (UTC) of a custom range of at most 3660 days; overrides days

try {
    $result = $apiInstance->getFreshnessTimeline($domain_id, $workspace_id, $days, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSitemapFreshnessApi->getFreshnessTimeline: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **days** | **int**| Preset day range: one of 7, 30, 90, 365, 730; ignored when start_date and end_date are given | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day (UTC) of a custom range; needs end_date | [optional] |
| **end_date** | **\DateTime**| Last day (UTC) of a custom range of at most 3660 days; overrides days | [optional] |

### Return type

[**\FlowHunt\Model\FreshnessTimelineResponse**](../Model/FreshnessTimelineResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `recheckFreshnessHost()`

```php
recheckFreshnessHost($domain_id, $workspace_id, $host): \FlowHunt\Model\FreshnessRecheckResponse
```

Recheck Freshness Host

Charge a credit and enqueue an immediate re-crawl of one host.  Returns ``409`` **without charging** when the host already ran inside its 23-hour window.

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


$apiInstance = new FlowHunt\Api\AmICitedSitemapFreshnessApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$host = 'host_example'; // string | Host to re-crawl now (must be in scope)

try {
    $result = $apiInstance->recheckFreshnessHost($domain_id, $workspace_id, $host);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedSitemapFreshnessApi->recheckFreshnessHost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **host** | **string**| Host to re-crawl now (must be in scope) | |

### Return type

[**\FlowHunt\Model\FreshnessRecheckResponse**](../Model/FreshnessRecheckResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
