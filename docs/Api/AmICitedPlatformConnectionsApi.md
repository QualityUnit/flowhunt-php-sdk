# FlowHunt\AmICitedPlatformConnectionsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**confirmImport()**](AmICitedPlatformConnectionsApi.md#confirmImport) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/import | Confirm Import |
| [**createImportQuote()**](AmICitedPlatformConnectionsApi.md#createImportQuote) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/import-quote | Create Import Quote |
| [**deleteDomainPlatformConnection()**](AmICitedPlatformConnectionsApi.md#deleteDomainPlatformConnection) | **DELETE** /v2/amicited/platform-connections/domains/{domain_id}/{platform} | Delete Domain Platform Connection |
| [**getDomainPlatformConnection()**](AmICitedPlatformConnectionsApi.md#getDomainPlatformConnection) | **GET** /v2/amicited/platform-connections/domains/{domain_id}/{platform} | Get Domain Platform Connection |
| [**listAvailablePlatformResources()**](AmICitedPlatformConnectionsApi.md#listAvailablePlatformResources) | **GET** /v2/amicited/platform-connections/resources/{platform} | List Available Platform Resources |
| [**listDomainPlatformConnections()**](AmICitedPlatformConnectionsApi.md#listDomainPlatformConnections) | **GET** /v2/amicited/platform-connections/domains/{domain_id} | List Domain Platform Connections |
| [**listImportOptions()**](AmICitedPlatformConnectionsApi.md#listImportOptions) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/import-options | List Import Options |
| [**listMetaCampaigns()**](AmICitedPlatformConnectionsApi.md#listMetaCampaigns) | **GET** /v2/amicited/platform-connections/domains/{domain_id}/meta/campaigns | List Meta Campaigns |
| [**listPlatformSyncStatuses()**](AmICitedPlatformConnectionsApi.md#listPlatformSyncStatuses) | **GET** /v2/amicited/platform-connections/sync-status | List Platform Sync Statuses |
| [**previewMetaCampaigns()**](AmICitedPlatformConnectionsApi.md#previewMetaCampaigns) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/meta/campaigns/preview | Preview Meta Campaigns |
| [**reimportHistory()**](AmICitedPlatformConnectionsApi.md#reimportHistory) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/reimport-history | Reimport History |
| [**retryImport()**](AmICitedPlatformConnectionsApi.md#retryImport) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/retry-import | Retry Import |
| [**setMetaCampaignScope()**](AmICitedPlatformConnectionsApi.md#setMetaCampaignScope) | **PUT** /v2/amicited/platform-connections/domains/{domain_id}/meta/campaign-scope | Set Meta Campaign Scope |
| [**upsertDomainPlatformConnection()**](AmICitedPlatformConnectionsApi.md#upsertDomainPlatformConnection) | **PUT** /v2/amicited/platform-connections/domains/{domain_id}/{platform} | Upsert Domain Platform Connection |


## `confirmImport()`

```php
confirmImport($domain_id, $platform, $workspace_id, $am_i_cited_import_confirm_request): \FlowHunt\Model\AmICitedImportQuoteResponse
```

Confirm Import

Accept a quote and start the historical import it priced.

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


$apiInstance = new FlowHunt\Api\AmICitedPlatformConnectionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$platform = new \FlowHunt\Model\\FlowHunt\Model\AmICitedPlatformPath(); // \FlowHunt\Model\AmICitedPlatformPath
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_import_confirm_request = new \FlowHunt\Model\AmICitedImportConfirmRequest(); // \FlowHunt\Model\AmICitedImportConfirmRequest

try {
    $result = $apiInstance->confirmImport($domain_id, $platform, $workspace_id, $am_i_cited_import_confirm_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPlatformConnectionsApi->confirmImport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **platform** | [**\FlowHunt\Model\AmICitedPlatformPath**](../Model/.md)|  | |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_import_confirm_request** | [**\FlowHunt\Model\AmICitedImportConfirmRequest**](../Model/AmICitedImportConfirmRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedImportQuoteResponse**](../Model/AmICitedImportQuoteResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createImportQuote()`

```php
createImportQuote($domain_id, $platform, $workspace_id, $am_i_cited_import_quote_request): \FlowHunt\Model\AmICitedImportQuoteResponse
```

Create Import Quote

Price the historical import a proposed mapping would run.  Takes the property the caller is about to map rather than reading a saved one: saving the mapping is what commits the workspace to daily storage charges, so the price comes first. Creating a mapping no longer starts an import on its own -- this quote, and the confirmation below, release it.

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


$apiInstance = new FlowHunt\Api\AmICitedPlatformConnectionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$platform = new \FlowHunt\Model\\FlowHunt\Model\AmICitedPlatformPath(); // \FlowHunt\Model\AmICitedPlatformPath
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_import_quote_request = new \FlowHunt\Model\AmICitedImportQuoteRequest(); // \FlowHunt\Model\AmICitedImportQuoteRequest

try {
    $result = $apiInstance->createImportQuote($domain_id, $platform, $workspace_id, $am_i_cited_import_quote_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPlatformConnectionsApi->createImportQuote: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **platform** | [**\FlowHunt\Model\AmICitedPlatformPath**](../Model/.md)|  | |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_import_quote_request** | [**\FlowHunt\Model\AmICitedImportQuoteRequest**](../Model/AmICitedImportQuoteRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedImportQuoteResponse**](../Model/AmICitedImportQuoteResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteDomainPlatformConnection()`

```php
deleteDomainPlatformConnection($domain_id, $platform, $workspace_id)
```

Delete Domain Platform Connection

Remove one domain platform mapping.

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


$apiInstance = new FlowHunt\Api\AmICitedPlatformConnectionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$platform = new \FlowHunt\Model\\FlowHunt\Model\AmICitedPlatformPath(); // \FlowHunt\Model\AmICitedPlatformPath
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $apiInstance->deleteDomainPlatformConnection($domain_id, $platform, $workspace_id);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPlatformConnectionsApi->deleteDomainPlatformConnection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **platform** | [**\FlowHunt\Model\AmICitedPlatformPath**](../Model/.md)|  | |
| **workspace_id** | **string**| Workspace scope | |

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

## `getDomainPlatformConnection()`

```php
getDomainPlatformConnection($domain_id, $platform, $workspace_id): \FlowHunt\Model\AmICitedPlatformConnectionResponse
```

Get Domain Platform Connection

Get one domain platform mapping, or null when it is unmapped.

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


$apiInstance = new FlowHunt\Api\AmICitedPlatformConnectionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$platform = new \FlowHunt\Model\\FlowHunt\Model\AmICitedPlatformPath(); // \FlowHunt\Model\AmICitedPlatformPath
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getDomainPlatformConnection($domain_id, $platform, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPlatformConnectionsApi->getDomainPlatformConnection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **platform** | [**\FlowHunt\Model\AmICitedPlatformPath**](../Model/.md)|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\AmICitedPlatformConnectionResponse**](../Model/AmICitedPlatformConnectionResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAvailablePlatformResources()`

```php
listAvailablePlatformResources($platform, $workspace_id): \FlowHunt\Model\AmICitedAvailablePlatformResourcesResponse
```

List Available Platform Resources

List live resources selectable for a platform.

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


$apiInstance = new FlowHunt\Api\AmICitedPlatformConnectionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$platform = new \FlowHunt\Model\\FlowHunt\Model\AmICitedPlatformPath(); // \FlowHunt\Model\AmICitedPlatformPath
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->listAvailablePlatformResources($platform, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPlatformConnectionsApi->listAvailablePlatformResources: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **platform** | [**\FlowHunt\Model\AmICitedPlatformPath**](../Model/.md)|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\AmICitedAvailablePlatformResourcesResponse**](../Model/AmICitedAvailablePlatformResourcesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listDomainPlatformConnections()`

```php
listDomainPlatformConnections($domain_id, $workspace_id): \FlowHunt\Model\AmICitedPlatformConnectionsResponse
```

List Domain Platform Connections

List every platform mapping for a domain.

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


$apiInstance = new FlowHunt\Api\AmICitedPlatformConnectionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->listDomainPlatformConnections($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPlatformConnectionsApi->listDomainPlatformConnections: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\AmICitedPlatformConnectionsResponse**](../Model/AmICitedPlatformConnectionsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listImportOptions()`

```php
listImportOptions($domain_id, $platform, $workspace_id, $am_i_cited_import_options_request): \FlowHunt\Model\AmICitedImportOptionsResponse
```

List Import Options

Price every offered backfill window for a property being considered.  One provider measurement prices every option, so the picker shows real prices rather than making the user quote each window to compare them. Nothing is persisted here: only the window chosen becomes a quote.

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


$apiInstance = new FlowHunt\Api\AmICitedPlatformConnectionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$platform = new \FlowHunt\Model\\FlowHunt\Model\AmICitedPlatformPath(); // \FlowHunt\Model\AmICitedPlatformPath
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_import_options_request = new \FlowHunt\Model\AmICitedImportOptionsRequest(); // \FlowHunt\Model\AmICitedImportOptionsRequest

try {
    $result = $apiInstance->listImportOptions($domain_id, $platform, $workspace_id, $am_i_cited_import_options_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPlatformConnectionsApi->listImportOptions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **platform** | [**\FlowHunt\Model\AmICitedPlatformPath**](../Model/.md)|  | |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_import_options_request** | [**\FlowHunt\Model\AmICitedImportOptionsRequest**](../Model/AmICitedImportOptionsRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedImportOptionsResponse**](../Model/AmICitedImportOptionsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listMetaCampaigns()`

```php
listMetaCampaigns($domain_id, $workspace_id): \FlowHunt\Model\AmICitedMetaCampaignAssignmentsResponse
```

List Meta Campaigns

List the mapped Meta accounts' campaigns and which domain imports each.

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


$apiInstance = new FlowHunt\Api\AmICitedPlatformConnectionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->listMetaCampaigns($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPlatformConnectionsApi->listMetaCampaigns: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\AmICitedMetaCampaignAssignmentsResponse**](../Model/AmICitedMetaCampaignAssignmentsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listPlatformSyncStatuses()`

```php
listPlatformSyncStatuses($workspace_id, $domain_id, $mart_tables, $start_date, $end_date, $comparison_start_date, $comparison_end_date): \FlowHunt\Model\AmICitedSyncReadinessResponse
```

List Platform Sync Statuses

Report import status and pending marts for requested report windows.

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


$apiInstance = new FlowHunt\Api\AmICitedPlatformConnectionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$mart_tables = array(new \FlowHunt\Model\\FlowHunt\Model\MartTable()); // \FlowHunt\Model\MartTable[]
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime

try {
    $result = $apiInstance->listPlatformSyncStatuses($workspace_id, $domain_id, $mart_tables, $start_date, $end_date, $comparison_start_date, $comparison_end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPlatformConnectionsApi->listPlatformSyncStatuses: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **mart_tables** | [**\FlowHunt\Model\MartTable[]**](../Model/\FlowHunt\Model\MartTable.md)|  | [optional] |
| **start_date** | **\DateTime**|  | [optional] |
| **end_date** | **\DateTime**|  | [optional] |
| **comparison_start_date** | **\DateTime**|  | [optional] |
| **comparison_end_date** | **\DateTime**|  | [optional] |

### Return type

[**\FlowHunt\Model\AmICitedSyncReadinessResponse**](../Model/AmICitedSyncReadinessResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `previewMetaCampaigns()`

```php
previewMetaCampaigns($domain_id, $workspace_id, $am_i_cited_meta_campaign_scope_request): \FlowHunt\Model\AmICitedMetaCampaignAssignmentsResponse
```

Preview Meta Campaigns

Show how a proposed scope would assign the campaigns, without saving it.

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


$apiInstance = new FlowHunt\Api\AmICitedPlatformConnectionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_meta_campaign_scope_request = new \FlowHunt\Model\AmICitedMetaCampaignScopeRequest(); // \FlowHunt\Model\AmICitedMetaCampaignScopeRequest

try {
    $result = $apiInstance->previewMetaCampaigns($domain_id, $workspace_id, $am_i_cited_meta_campaign_scope_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPlatformConnectionsApi->previewMetaCampaigns: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_meta_campaign_scope_request** | [**\FlowHunt\Model\AmICitedMetaCampaignScopeRequest**](../Model/AmICitedMetaCampaignScopeRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedMetaCampaignAssignmentsResponse**](../Model/AmICitedMetaCampaignAssignmentsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `reimportHistory()`

```php
reimportHistory($domain_id, $platform, $workspace_id)
```

Reimport History

Re-import a paid platform's whole history now, free of a quote.  For a source that reads healthy while holding gaps. Answers 409 for a platform without a history re-import and while an import is running.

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


$apiInstance = new FlowHunt\Api\AmICitedPlatformConnectionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$platform = new \FlowHunt\Model\\FlowHunt\Model\AmICitedPlatformPath(); // \FlowHunt\Model\AmICitedPlatformPath
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $apiInstance->reimportHistory($domain_id, $platform, $workspace_id);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPlatformConnectionsApi->reimportHistory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **platform** | [**\FlowHunt\Model\AmICitedPlatformPath**](../Model/.md)|  | |
| **workspace_id** | **string**| Workspace scope | |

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

## `retryImport()`

```php
retryImport($domain_id, $platform, $workspace_id)
```

Retry Import

Re-run the daily import now, free of a quote.  Only an import that failed or stopped partway can be retried; anything else answers 409.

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


$apiInstance = new FlowHunt\Api\AmICitedPlatformConnectionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$platform = new \FlowHunt\Model\\FlowHunt\Model\AmICitedPlatformPath(); // \FlowHunt\Model\AmICitedPlatformPath
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $apiInstance->retryImport($domain_id, $platform, $workspace_id);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPlatformConnectionsApi->retryImport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **platform** | [**\FlowHunt\Model\AmICitedPlatformPath**](../Model/.md)|  | |
| **workspace_id** | **string**| Workspace scope | |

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

## `setMetaCampaignScope()`

```php
setMetaCampaignScope($domain_id, $workspace_id, $am_i_cited_meta_campaign_scope_request): \FlowHunt\Model\AmICitedMetaCampaignAssignmentsResponse
```

Set Meta Campaign Scope

Save the scope and re-import the domain's Meta history under it.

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


$apiInstance = new FlowHunt\Api\AmICitedPlatformConnectionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_meta_campaign_scope_request = new \FlowHunt\Model\AmICitedMetaCampaignScopeRequest(); // \FlowHunt\Model\AmICitedMetaCampaignScopeRequest

try {
    $result = $apiInstance->setMetaCampaignScope($domain_id, $workspace_id, $am_i_cited_meta_campaign_scope_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPlatformConnectionsApi->setMetaCampaignScope: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_meta_campaign_scope_request** | [**\FlowHunt\Model\AmICitedMetaCampaignScopeRequest**](../Model/AmICitedMetaCampaignScopeRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedMetaCampaignAssignmentsResponse**](../Model/AmICitedMetaCampaignAssignmentsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `upsertDomainPlatformConnection()`

```php
upsertDomainPlatformConnection($domain_id, $platform, $workspace_id, $am_i_cited_platform_connection_upsert_request): \FlowHunt\Model\AmICitedPlatformConnectionResponse
```

Upsert Domain Platform Connection

Create or replace one domain platform mapping.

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


$apiInstance = new FlowHunt\Api\AmICitedPlatformConnectionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$platform = new \FlowHunt\Model\\FlowHunt\Model\AmICitedPlatformPath(); // \FlowHunt\Model\AmICitedPlatformPath
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_platform_connection_upsert_request = new \FlowHunt\Model\AmICitedPlatformConnectionUpsertRequest(); // \FlowHunt\Model\AmICitedPlatformConnectionUpsertRequest

try {
    $result = $apiInstance->upsertDomainPlatformConnection($domain_id, $platform, $workspace_id, $am_i_cited_platform_connection_upsert_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedPlatformConnectionsApi->upsertDomainPlatformConnection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **platform** | [**\FlowHunt\Model\AmICitedPlatformPath**](../Model/.md)|  | |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_platform_connection_upsert_request** | [**\FlowHunt\Model\AmICitedPlatformConnectionUpsertRequest**](../Model/AmICitedPlatformConnectionUpsertRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedPlatformConnectionResponse**](../Model/AmICitedPlatformConnectionResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
