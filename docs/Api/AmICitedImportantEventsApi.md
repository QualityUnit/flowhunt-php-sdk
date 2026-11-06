# FlowHunt\AmICitedImportantEventsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getImportantEventCountries()**](AmICitedImportantEventsApi.md#getImportantEventCountries) | **GET** /v2/amicited/important-events/countries | Get Important Event Countries |
| [**getImportantEventImpact()**](AmICitedImportantEventsApi.md#getImportantEventImpact) | **GET** /v2/amicited/important-events/impact | Get Important Event Impact |
| [**getImportantEventImpactBatch()**](AmICitedImportantEventsApi.md#getImportantEventImpactBatch) | **GET** /v2/amicited/important-events/impact/batch | Get Important Event Impact Batch |
| [**getImportantEventImpactMetrics()**](AmICitedImportantEventsApi.md#getImportantEventImpactMetrics) | **GET** /v2/amicited/important-events/impact/metrics | Get Important Event Impact Metrics |
| [**getImportantEventProfile()**](AmICitedImportantEventsApi.md#getImportantEventProfile) | **GET** /v2/amicited/important-events/profile | Get Important Event Profile |
| [**getImportantEvents()**](AmICitedImportantEventsApi.md#getImportantEvents) | **GET** /v2/amicited/important-events | Get Important Events |
| [**updateImportantEventProfile()**](AmICitedImportantEventsApi.md#updateImportantEventProfile) | **PUT** /v2/amicited/important-events/profile | Update Important Event Profile |


## `getImportantEventCountries()`

```php
getImportantEventCountries($workspace_id, $domain_id): \FlowHunt\Model\ImportantEventCountriesResponse
```

Get Important Event Countries

Return the Nager.Date supported-country catalog for the picker.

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


$apiInstance = new FlowHunt\Api\AmICitedImportantEventsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string

try {
    $result = $apiInstance->getImportantEventCountries($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedImportantEventsApi->getImportantEventCountries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\ImportantEventCountriesResponse**](../Model/ImportantEventCountriesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getImportantEventImpact()`

```php
getImportantEventImpact($workspace_id, $domain_id, $event_key, $event_date, $metric_key, $country_code, $geography, $lead_days, $after_days, $yoy): \FlowHunt\Model\ImportantEventImpactResponse
```

Get Important Event Impact

Return one event's associated change on one metric, over one window.  This is an association, not a causal verdict: ``status`` and ``reason`` say plainly when the comparison is not yet ready, not fully covered, or not measurable for the requested geography.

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


$apiInstance = new FlowHunt\Api\AmICitedImportantEventsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$event_key = 'event_key_example'; // string
$event_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$metric_key = array('metric_key_example'); // string[]
$country_code = 'country_code_example'; // string
$geography = new \FlowHunt\Model\\FlowHunt\Model\ImpactGeography(); // \FlowHunt\Model\ImpactGeography
$lead_days = 56; // int
$after_days = 56; // int
$yoy = true; // bool

try {
    $result = $apiInstance->getImportantEventImpact($workspace_id, $domain_id, $event_key, $event_date, $metric_key, $country_code, $geography, $lead_days, $after_days, $yoy);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedImportantEventsApi->getImportantEventImpact: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **event_key** | **string**|  | |
| **event_date** | **\DateTime**|  | |
| **metric_key** | [**string[]**](../Model/string.md)|  | [optional] |
| **country_code** | **string**|  | [optional] |
| **geography** | [**\FlowHunt\Model\ImpactGeography**](../Model/.md)|  | [optional] |
| **lead_days** | **int**|  | [optional] |
| **after_days** | **int**|  | [optional] |
| **yoy** | **bool**|  | [optional] [default to true] |

### Return type

[**\FlowHunt\Model\ImportantEventImpactResponse**](../Model/ImportantEventImpactResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getImportantEventImpactBatch()`

```php
getImportantEventImpactBatch($workspace_id, $domain_id, $start_date, $end_date, $metric_key, $country_code, $source, $include_search_incidents): \FlowHunt\Model\ImportantEventImpactBatchResponse
```

Get Important Event Impact Batch

Return every event's before/after association for one metric, in one pass.  For the report list and the calendar, not the full panel: one metric, kind-default windows, no year-over-year -- see the application service for the read-count bound this holds to.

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


$apiInstance = new FlowHunt\Api\AmICitedImportantEventsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$metric_key = 'metric_key_example'; // string
$country_code = array('country_code_example'); // string[]
$source = array(new \FlowHunt\Model\\FlowHunt\Model\ImportantEventSource()); // \FlowHunt\Model\ImportantEventSource[]
$include_search_incidents = false; // bool

try {
    $result = $apiInstance->getImportantEventImpactBatch($workspace_id, $domain_id, $start_date, $end_date, $metric_key, $country_code, $source, $include_search_incidents);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedImportantEventsApi->getImportantEventImpactBatch: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **metric_key** | **string**|  | |
| **country_code** | [**string[]**](../Model/string.md)|  | [optional] |
| **source** | [**\FlowHunt\Model\ImportantEventSource[]**](../Model/\FlowHunt\Model\ImportantEventSource.md)|  | [optional] |
| **include_search_incidents** | **bool**|  | [optional] [default to false] |

### Return type

[**\FlowHunt\Model\ImportantEventImpactBatchResponse**](../Model/ImportantEventImpactBatchResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getImportantEventImpactMetrics()`

```php
getImportantEventImpactMetrics($workspace_id, $domain_id): \FlowHunt\Model\ImportantEventImpactMetricsResponse
```

Get Important Event Impact Metrics

Return the metrics this domain can measure event impact for.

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


$apiInstance = new FlowHunt\Api\AmICitedImportantEventsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string

try {
    $result = $apiInstance->getImportantEventImpactMetrics($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedImportantEventsApi->getImportantEventImpactMetrics: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\ImportantEventImpactMetricsResponse**](../Model/ImportantEventImpactMetricsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getImportantEventProfile()`

```php
getImportantEventProfile($workspace_id, $domain_id): \FlowHunt\Model\AmICitedImportantEventProfileResponse
```

Get Important Event Profile

Return the domain's saved markets and alert settings, or the empty default.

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


$apiInstance = new FlowHunt\Api\AmICitedImportantEventsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string

try {
    $result = $apiInstance->getImportantEventProfile($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedImportantEventsApi->getImportantEventProfile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\AmICitedImportantEventProfileResponse**](../Model/AmICitedImportantEventProfileResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getImportantEvents()`

```php
getImportantEvents($workspace_id, $domain_id, $start_date, $end_date, $country_code, $subdivision_code, $source, $holiday_type, $national_only, $include_search_incidents): \FlowHunt\Model\ImportantEventsResponse
```

Get Important Events

Return every public holiday and Google Search ranking update in the window.  Empty ``country_code`` is valid: Nager then contributes nothing and only Google's global feed (when requested) is read. ``partial=true`` marks a response where at least one requested slice came back stale or incomplete; a 503 means every requested slice failed outright.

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


$apiInstance = new FlowHunt\Api\AmICitedImportantEventsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$country_code = array('country_code_example'); // string[]
$subdivision_code = array('subdivision_code_example'); // string[]
$source = array(new \FlowHunt\Model\\FlowHunt\Model\ImportantEventSource()); // \FlowHunt\Model\ImportantEventSource[]
$holiday_type = array('holiday_type_example'); // string[]
$national_only = false; // bool
$include_search_incidents = false; // bool

try {
    $result = $apiInstance->getImportantEvents($workspace_id, $domain_id, $start_date, $end_date, $country_code, $subdivision_code, $source, $holiday_type, $national_only, $include_search_incidents);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedImportantEventsApi->getImportantEvents: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start_date** | **\DateTime**|  | |
| **end_date** | **\DateTime**|  | |
| **country_code** | [**string[]**](../Model/string.md)|  | [optional] |
| **subdivision_code** | [**string[]**](../Model/string.md)|  | [optional] |
| **source** | [**\FlowHunt\Model\ImportantEventSource[]**](../Model/\FlowHunt\Model\ImportantEventSource.md)|  | [optional] |
| **holiday_type** | [**string[]**](../Model/string.md)|  | [optional] |
| **national_only** | **bool**|  | [optional] [default to false] |
| **include_search_incidents** | **bool**|  | [optional] [default to false] |

### Return type

[**\FlowHunt\Model\ImportantEventsResponse**](../Model/ImportantEventsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateImportantEventProfile()`

```php
updateImportantEventProfile($workspace_id, $domain_id, $am_i_cited_important_event_profile_update_request): \FlowHunt\Model\AmICitedImportantEventProfileResponse
```

Update Important Event Profile

Save the domain's markets and alert settings.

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


$apiInstance = new FlowHunt\Api\AmICitedImportantEventsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Exact domain scope
$am_i_cited_important_event_profile_update_request = new \FlowHunt\Model\AmICitedImportantEventProfileUpdateRequest(); // \FlowHunt\Model\AmICitedImportantEventProfileUpdateRequest

try {
    $result = $apiInstance->updateImportantEventProfile($workspace_id, $domain_id, $am_i_cited_important_event_profile_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedImportantEventsApi->updateImportantEventProfile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Exact domain scope | |
| **am_i_cited_important_event_profile_update_request** | [**\FlowHunt\Model\AmICitedImportantEventProfileUpdateRequest**](../Model/AmICitedImportantEventProfileUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedImportantEventProfileResponse**](../Model/AmICitedImportantEventProfileResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
