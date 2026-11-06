# FlowHunt\AmICitedCompetitorsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**bulkCreateAmicitedCompetitors()**](AmICitedCompetitorsApi.md#bulkCreateAmicitedCompetitors) | **POST** /v2/amicited/competitors/bulk | Bulk Create Amicited Competitors |
| [**createAmicitedBrandOverride()**](AmICitedCompetitorsApi.md#createAmicitedBrandOverride) | **POST** /v2/amicited/domains/{domain_id}/brand-overrides | Create Amicited Brand Override |
| [**createAmicitedCompetitor()**](AmICitedCompetitorsApi.md#createAmicitedCompetitor) | **POST** /v2/amicited/competitors/create | Create Amicited Competitor |
| [**deleteAmicitedBrandOverride()**](AmICitedCompetitorsApi.md#deleteAmicitedBrandOverride) | **DELETE** /v2/amicited/domains/{domain_id}/brand-overrides/{override_id} | Delete Amicited Brand Override |
| [**deleteAmicitedCompetitor()**](AmICitedCompetitorsApi.md#deleteAmicitedCompetitor) | **DELETE** /v2/amicited/domains/{domain_id}/competitors/{competitor_id} | Delete Amicited Competitor |
| [**listAmicitedBrandOverrides()**](AmICitedCompetitorsApi.md#listAmicitedBrandOverrides) | **GET** /v2/amicited/domains/{domain_id}/brand-overrides | List Amicited Brand Overrides |
| [**listAmicitedCompetitorCandidates()**](AmICitedCompetitorsApi.md#listAmicitedCompetitorCandidates) | **GET** /v2/amicited/competitors/candidates | List Amicited Competitor Candidates |
| [**listAmicitedCompetitors()**](AmICitedCompetitorsApi.md#listAmicitedCompetitors) | **GET** /v2/amicited/competitors | List Amicited Competitors |
| [**updateAmicitedCompetitor()**](AmICitedCompetitorsApi.md#updateAmicitedCompetitor) | **PUT** /v2/amicited/domains/{domain_id}/competitors/{competitor_id} | Update Amicited Competitor |


## `bulkCreateAmicitedCompetitors()`

```php
bulkCreateAmicitedCompetitors($workspace_id, $domain_id, $am_i_cited_competitor_bulk_create_request): \FlowHunt\Model\AmICitedCompetitorResponse[]
```

Bulk Create Amicited Competitors

Bulk-create AmICited competitors for a domain.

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


$apiInstance = new FlowHunt\Api\AmICitedCompetitorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string | AmICited domain to add competitors to
$am_i_cited_competitor_bulk_create_request = new \FlowHunt\Model\AmICitedCompetitorBulkCreateRequest(); // \FlowHunt\Model\AmICitedCompetitorBulkCreateRequest

try {
    $result = $apiInstance->bulkCreateAmicitedCompetitors($workspace_id, $domain_id, $am_i_cited_competitor_bulk_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedCompetitorsApi->bulkCreateAmicitedCompetitors: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**| AmICited domain to add competitors to | |
| **am_i_cited_competitor_bulk_create_request** | [**\FlowHunt\Model\AmICitedCompetitorBulkCreateRequest**](../Model/AmICitedCompetitorBulkCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedCompetitorResponse[]**](../Model/AmICitedCompetitorResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createAmicitedBrandOverride()`

```php
createAmicitedBrandOverride($domain_id, $workspace_id, $am_i_cited_brand_override_create_request): \FlowHunt\Model\AmICitedBrandOverrideResponse
```

Create Amicited Brand Override

Merge a brand into another, or never suggest it as a competitor.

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


$apiInstance = new FlowHunt\Api\AmICitedCompetitorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_brand_override_create_request = new \FlowHunt\Model\AmICitedBrandOverrideCreateRequest(); // \FlowHunt\Model\AmICitedBrandOverrideCreateRequest

try {
    $result = $apiInstance->createAmicitedBrandOverride($domain_id, $workspace_id, $am_i_cited_brand_override_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedCompetitorsApi->createAmicitedBrandOverride: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **am_i_cited_brand_override_create_request** | [**\FlowHunt\Model\AmICitedBrandOverrideCreateRequest**](../Model/AmICitedBrandOverrideCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedBrandOverrideResponse**](../Model/AmICitedBrandOverrideResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createAmicitedCompetitor()`

```php
createAmicitedCompetitor($workspace_id, $domain_id, $am_i_cited_competitor_create_request): \FlowHunt\Model\AmICitedCompetitorResponse
```

Create Amicited Competitor

Create an AmICited competitor for a domain.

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


$apiInstance = new FlowHunt\Api\AmICitedCompetitorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string | AmICited domain to add the competitor to
$am_i_cited_competitor_create_request = new \FlowHunt\Model\AmICitedCompetitorCreateRequest(); // \FlowHunt\Model\AmICitedCompetitorCreateRequest

try {
    $result = $apiInstance->createAmicitedCompetitor($workspace_id, $domain_id, $am_i_cited_competitor_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedCompetitorsApi->createAmicitedCompetitor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**| AmICited domain to add the competitor to | |
| **am_i_cited_competitor_create_request** | [**\FlowHunt\Model\AmICitedCompetitorCreateRequest**](../Model/AmICitedCompetitorCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedCompetitorResponse**](../Model/AmICitedCompetitorResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteAmicitedBrandOverride()`

```php
deleteAmicitedBrandOverride($domain_id, $override_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Amicited Brand Override

Undo a merge or hide.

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


$apiInstance = new FlowHunt\Api\AmICitedCompetitorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$override_id = 'override_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->deleteAmicitedBrandOverride($domain_id, $override_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedCompetitorsApi->deleteAmicitedBrandOverride: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **override_id** | **string**|  | |
| **workspace_id** | **string**|  | |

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

## `deleteAmicitedCompetitor()`

```php
deleteAmicitedCompetitor($competitor_id, $domain_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Amicited Competitor

Delete an AmICited competitor.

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


$apiInstance = new FlowHunt\Api\AmICitedCompetitorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$competitor_id = 'competitor_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->deleteAmicitedCompetitor($competitor_id, $domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedCompetitorsApi->deleteAmicitedCompetitor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **competitor_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |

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

## `listAmicitedBrandOverrides()`

```php
listAmicitedBrandOverrides($domain_id, $workspace_id): \FlowHunt\Model\AmICitedBrandOverrideListResponse
```

List Amicited Brand Overrides

List the domain's merged and hidden brands.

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


$apiInstance = new FlowHunt\Api\AmICitedCompetitorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->listAmicitedBrandOverrides($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedCompetitorsApi->listAmicitedBrandOverrides: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\AmICitedBrandOverrideListResponse**](../Model/AmICitedBrandOverrideListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAmicitedCompetitorCandidates()`

```php
listAmicitedCompetitorCandidates($workspace_id, $domain_id, $days, $start_date, $end_date, $provider, $country): \FlowHunt\Model\AmICitedCompetitorCandidatesResponse
```

List Amicited Competitor Candidates

Untracked brands AI answers name beside this domain or its tracked competitors, strongest first (a co-cited answer counts twice), with their prompts and engines (#9844).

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


$apiInstance = new FlowHunt\Api\AmICitedCompetitorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string | AmICited domain to find rivals for
$days = 30; // int | Window size ending today (UTC).
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of a custom range (UTC). With end_date, overrides days.
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of a custom range, inclusive (UTC).
$provider = 'provider_example'; // string | Restrict to one AI provider. Omit for all providers.
$country = 'country_example'; // string | Restrict to one tracking country (ISO alpha-2).

try {
    $result = $apiInstance->listAmicitedCompetitorCandidates($workspace_id, $domain_id, $days, $start_date, $end_date, $provider, $country);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedCompetitorsApi->listAmicitedCompetitorCandidates: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**| AmICited domain to find rivals for | |
| **days** | **int**| Window size ending today (UTC). | [optional] [default to 30] |
| **start_date** | **\DateTime**| First day of a custom range (UTC). With end_date, overrides days. | [optional] |
| **end_date** | **\DateTime**| Last day of a custom range, inclusive (UTC). | [optional] |
| **provider** | **string**| Restrict to one AI provider. Omit for all providers. | [optional] |
| **country** | **string**| Restrict to one tracking country (ISO alpha-2). | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedCompetitorCandidatesResponse**](../Model/AmICitedCompetitorCandidatesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAmicitedCompetitors()`

```php
listAmicitedCompetitors($workspace_id, $domain_id): \FlowHunt\Model\AmICitedCompetitorListResponse
```

List Amicited Competitors

List the AmICited competitors for a domain.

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


$apiInstance = new FlowHunt\Api\AmICitedCompetitorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string | AmICited domain to list competitors for

try {
    $result = $apiInstance->listAmicitedCompetitors($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedCompetitorsApi->listAmicitedCompetitors: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**| AmICited domain to list competitors for | |

### Return type

[**\FlowHunt\Model\AmICitedCompetitorListResponse**](../Model/AmICitedCompetitorListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateAmicitedCompetitor()`

```php
updateAmicitedCompetitor($competitor_id, $domain_id, $workspace_id, $am_i_cited_competitor_update_request): \FlowHunt\Model\AmICitedCompetitorResponse
```

Update Amicited Competitor

Update an AmICited competitor.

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


$apiInstance = new FlowHunt\Api\AmICitedCompetitorsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$competitor_id = 'competitor_id_example'; // string
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$am_i_cited_competitor_update_request = new \FlowHunt\Model\AmICitedCompetitorUpdateRequest(); // \FlowHunt\Model\AmICitedCompetitorUpdateRequest

try {
    $result = $apiInstance->updateAmicitedCompetitor($competitor_id, $domain_id, $workspace_id, $am_i_cited_competitor_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedCompetitorsApi->updateAmicitedCompetitor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **competitor_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **am_i_cited_competitor_update_request** | [**\FlowHunt\Model\AmICitedCompetitorUpdateRequest**](../Model/AmICitedCompetitorUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedCompetitorResponse**](../Model/AmICitedCompetitorResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
