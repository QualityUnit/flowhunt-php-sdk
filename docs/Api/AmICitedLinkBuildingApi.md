# FlowHunt\AmICitedLinkBuildingApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**applyNow()**](AmICitedLinkBuildingApi.md#applyNow) | **POST** /v2/amicited/domains/{domain_id}/link-building/apply | Apply Now |
| [**createRule()**](AmICitedLinkBuildingApi.md#createRule) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules | Create Rule |
| [**deleteRule()**](AmICitedLinkBuildingApi.md#deleteRule) | **DELETE** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id} | Delete Rule |
| [**deleteRulesBulk()**](AmICitedLinkBuildingApi.md#deleteRulesBulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-delete | Delete Rules Bulk |
| [**disableSuggestion()**](AmICitedLinkBuildingApi.md#disableSuggestion) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/{suggestion_id}/disable | Disable Suggestion |
| [**enableSuggestion()**](AmICitedLinkBuildingApi.md#enableSuggestion) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/{suggestion_id}/enable | Enable Suggestion |
| [**exportPlacements()**](AmICitedLinkBuildingApi.md#exportPlacements) | **GET** /v2/amicited/domains/{domain_id}/link-building/placements/export | Export Placements |
| [**exportRules()**](AmICitedLinkBuildingApi.md#exportRules) | **GET** /v2/amicited/domains/{domain_id}/link-building/rules/export | Export Rules |
| [**exportRuns()**](AmICitedLinkBuildingApi.md#exportRuns) | **GET** /v2/amicited/domains/{domain_id}/link-building/runs/export | Export Runs |
| [**exportSuggestions()**](AmICitedLinkBuildingApi.md#exportSuggestions) | **GET** /v2/amicited/domains/{domain_id}/link-building/suggestions/export | Export Suggestions |
| [**generateNow()**](AmICitedLinkBuildingApi.md#generateNow) | **POST** /v2/amicited/domains/{domain_id}/link-building/generate | Generate Now |
| [**getCapacity()**](AmICitedLinkBuildingApi.md#getCapacity) | **GET** /v2/amicited/domains/{domain_id}/link-building/capacity | Get Capacity |
| [**getRule()**](AmICitedLinkBuildingApi.md#getRule) | **GET** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id} | Get Rule |
| [**getSettings()**](AmICitedLinkBuildingApi.md#getSettings) | **GET** /v2/amicited/domains/{domain_id}/link-building/settings | Get Settings |
| [**importRulesCsv()**](AmICitedLinkBuildingApi.md#importRulesCsv) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/import | Import Rules Csv |
| [**listLocales()**](AmICitedLinkBuildingApi.md#listLocales) | **GET** /v2/amicited/domains/{domain_id}/link-building/locales | List Locales |
| [**listPlacements()**](AmICitedLinkBuildingApi.md#listPlacements) | **GET** /v2/amicited/domains/{domain_id}/link-building/placements | List Placements |
| [**listRules()**](AmICitedLinkBuildingApi.md#listRules) | **GET** /v2/amicited/domains/{domain_id}/link-building/rules | List Rules |
| [**listRuns()**](AmICitedLinkBuildingApi.md#listRuns) | **GET** /v2/amicited/domains/{domain_id}/link-building/runs | List Runs |
| [**listSuggestions()**](AmICitedLinkBuildingApi.md#listSuggestions) | **GET** /v2/amicited/domains/{domain_id}/link-building/suggestions | List Suggestions |
| [**pauseRule()**](AmICitedLinkBuildingApi.md#pauseRule) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id}/pause | Pause Rule |
| [**previewUrl()**](AmICitedLinkBuildingApi.md#previewUrl) | **GET** /v2/amicited/domains/{domain_id}/link-building/suggestions/preview | Preview Url |
| [**refreshPageSuggestions()**](AmICitedLinkBuildingApi.md#refreshPageSuggestions) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/pages/refresh | Refresh Page Suggestions |
| [**removeAll()**](AmICitedLinkBuildingApi.md#removeAll) | **POST** /v2/amicited/domains/{domain_id}/link-building/remove | Remove All |
| [**resumeRule()**](AmICitedLinkBuildingApi.md#resumeRule) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id}/resume | Resume Rule |
| [**setRulesLocaleBulk()**](AmICitedLinkBuildingApi.md#setRulesLocaleBulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-locale | Set Rules Locale Bulk |
| [**setRulesPriorityBulk()**](AmICitedLinkBuildingApi.md#setRulesPriorityBulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-priority | Set Rules Priority Bulk |
| [**setRulesStatusBulk()**](AmICitedLinkBuildingApi.md#setRulesStatusBulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-status | Set Rules Status Bulk |
| [**setSuggestionsEnabledBulk()**](AmICitedLinkBuildingApi.md#setSuggestionsEnabledBulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/bulk-enabled | Set Suggestions Enabled Bulk |
| [**updateRule()**](AmICitedLinkBuildingApi.md#updateRule) | **PATCH** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id} | Update Rule |
| [**updateSettings()**](AmICitedLinkBuildingApi.md#updateSettings) | **PATCH** /v2/amicited/domains/{domain_id}/link-building/settings | Update Settings |


## `applyNow()`

```php
applyNow($domain_id, $workspace_id): \FlowHunt\Model\Completed
```

Apply Now

Queue a full apply run over the connected shop.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->applyNow($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->applyNow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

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

## `createRule()`

```php
createRule($domain_id, $workspace_id, $link_rule_create_request): \FlowHunt\Model\LinkRuleSchema
```

Create Rule

Create one keyword-to-URL rule.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_rule_create_request = new \FlowHunt\Model\LinkRuleCreateRequest(); // \FlowHunt\Model\LinkRuleCreateRequest

try {
    $result = $apiInstance->createRule($domain_id, $workspace_id, $link_rule_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->createRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **link_rule_create_request** | [**\FlowHunt\Model\LinkRuleCreateRequest**](../Model/LinkRuleCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkRuleSchema**](../Model/LinkRuleSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteRule()`

```php
deleteRule($domain_id, $rule_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Rule

Delete one rule.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$rule_id = 'rule_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->deleteRule($domain_id, $rule_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->deleteRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **rule_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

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

## `deleteRulesBulk()`

```php
deleteRulesBulk($domain_id, $workspace_id, $link_rule_bulk_ids_request): \FlowHunt\Model\LinkRuleBulkResultResponse
```

Delete Rules Bulk

Delete many rules at once, by id or by filter (POST so the id list or filter travels in the body).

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_rule_bulk_ids_request = new \FlowHunt\Model\LinkRuleBulkIdsRequest(); // \FlowHunt\Model\LinkRuleBulkIdsRequest

try {
    $result = $apiInstance->deleteRulesBulk($domain_id, $workspace_id, $link_rule_bulk_ids_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->deleteRulesBulk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **link_rule_bulk_ids_request** | [**\FlowHunt\Model\LinkRuleBulkIdsRequest**](../Model/LinkRuleBulkIdsRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkRuleBulkResultResponse**](../Model/LinkRuleBulkResultResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `disableSuggestion()`

```php
disableSuggestion($domain_id, $suggestion_id, $workspace_id): \FlowHunt\Model\AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema
```

Disable Suggestion

Take one suggestion out of the next apply run without deleting it.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$suggestion_id = 'suggestion_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->disableSuggestion($domain_id, $suggestion_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->disableSuggestion: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **suggestion_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema**](../Model/AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `enableSuggestion()`

```php
enableSuggestion($domain_id, $suggestion_id, $workspace_id): \FlowHunt\Model\AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema
```

Enable Suggestion

Turn one suggestion back on before the next apply run.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$suggestion_id = 'suggestion_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->enableSuggestion($domain_id, $suggestion_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->enableSuggestion: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **suggestion_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema**](../Model/AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `exportPlacements()`

```php
exportPlacements($domain_id, $workspace_id, $filter, $rule_id, $sort, $sort_order, $page, $page_size): \FlowHunt\Model\LinkPlacementListResponse
```

Export Placements

Return every placement the filter matches, unpaged, for CSV export.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$filter = array('filter_example'); // string[]
$rule_id = 'rule_id_example'; // string
$sort = new \FlowHunt\Model\\FlowHunt\Model\LinkPlacementSort(); // \FlowHunt\Model\LinkPlacementSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\LinkRuleSortOrder(); // \FlowHunt\Model\LinkRuleSortOrder
$page = 1; // int
$page_size = 50; // int

try {
    $result = $apiInstance->exportPlacements($domain_id, $workspace_id, $filter, $rule_id, $sort, $sort_order, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->exportPlacements: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **rule_id** | **string**|  | [optional] |
| **sort** | [**\FlowHunt\Model\LinkPlacementSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\LinkRuleSortOrder**](../Model/.md)|  | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **page_size** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\LinkPlacementListResponse**](../Model/LinkPlacementListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `exportRules()`

```php
exportRules($domain_id, $workspace_id, $filter, $sort, $sort_order, $page, $page_size): \FlowHunt\Model\LinkRuleListResponse
```

Export Rules

Return every rule the filter matches, unpaged, for the table's CSV export.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$filter = array('filter_example'); // string[]
$sort = new \FlowHunt\Model\\FlowHunt\Model\LinkRuleSort(); // \FlowHunt\Model\LinkRuleSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\LinkRuleSortOrder(); // \FlowHunt\Model\LinkRuleSortOrder
$page = 1; // int
$page_size = 50; // int

try {
    $result = $apiInstance->exportRules($domain_id, $workspace_id, $filter, $sort, $sort_order, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->exportRules: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **sort** | [**\FlowHunt\Model\LinkRuleSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\LinkRuleSortOrder**](../Model/.md)|  | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **page_size** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\LinkRuleListResponse**](../Model/LinkRuleListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `exportRuns()`

```php
exportRuns($domain_id, $workspace_id, $filter, $started_after, $started_before, $sort, $sort_order, $page, $page_size): \FlowHunt\Model\LinkRunListResponse
```

Export Runs

Return every run the filter matches, unpaged, for the table's CSV export.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$filter = array('filter_example'); // string[]
$started_after = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$started_before = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$sort = new \FlowHunt\Model\\FlowHunt\Model\LinkRunSort(); // \FlowHunt\Model\LinkRunSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\LinkRuleSortOrder(); // \FlowHunt\Model\LinkRuleSortOrder
$page = 1; // int
$page_size = 50; // int

try {
    $result = $apiInstance->exportRuns($domain_id, $workspace_id, $filter, $started_after, $started_before, $sort, $sort_order, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->exportRuns: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **started_after** | **\DateTime**|  | [optional] |
| **started_before** | **\DateTime**|  | [optional] |
| **sort** | [**\FlowHunt\Model\LinkRunSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\LinkRuleSortOrder**](../Model/.md)|  | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **page_size** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\LinkRunListResponse**](../Model/LinkRunListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `exportSuggestions()`

```php
exportSuggestions($domain_id, $workspace_id, $filter, $rule_id, $sort, $sort_order, $page, $page_size): \FlowHunt\Model\LinkSuggestionListResponse
```

Export Suggestions

Return every suggestion the filter matches, unpaged, for CSV export.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$filter = array('filter_example'); // string[]
$rule_id = 'rule_id_example'; // string
$sort = new \FlowHunt\Model\\FlowHunt\Model\LinkSuggestionSort(); // \FlowHunt\Model\LinkSuggestionSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\LinkRuleSortOrder(); // \FlowHunt\Model\LinkRuleSortOrder
$page = 1; // int
$page_size = 50; // int

try {
    $result = $apiInstance->exportSuggestions($domain_id, $workspace_id, $filter, $rule_id, $sort, $sort_order, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->exportSuggestions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **rule_id** | **string**|  | [optional] |
| **sort** | [**\FlowHunt\Model\LinkSuggestionSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\LinkRuleSortOrder**](../Model/.md)|  | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **page_size** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\LinkSuggestionListResponse**](../Model/LinkSuggestionListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `generateNow()`

```php
generateNow($domain_id, $workspace_id): \FlowHunt\Model\Completed
```

Generate Now

Queue a walk that finds what the rules would write, without writing it.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->generateNow($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->generateNow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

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

## `getCapacity()`

```php
getCapacity($domain_id, $workspace_id): \FlowHunt\Model\LinkRuleCapacityResponse
```

Get Capacity

Return the workspace's rule count against its plan cap.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getCapacity($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->getCapacity: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\LinkRuleCapacityResponse**](../Model/LinkRuleCapacityResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getRule()`

```php
getRule($domain_id, $rule_id, $workspace_id): \FlowHunt\Model\LinkRuleSchema
```

Get Rule

Return one rule.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$rule_id = 'rule_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getRule($domain_id, $rule_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->getRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **rule_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\LinkRuleSchema**](../Model/LinkRuleSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getSettings()`

```php
getSettings($domain_id, $workspace_id): \FlowHunt\Model\LinkBuildingSettingsResponse
```

Get Settings

Return the domain's link building switch, policy and counters.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getSettings($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->getSettings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\LinkBuildingSettingsResponse**](../Model/LinkBuildingSettingsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `importRulesCsv()`

```php
importRulesCsv($domain_id, $workspace_id, $file): \FlowHunt\Model\LinkRuleImportStartResponse
```

Import Rules Csv

Upload a CSV of rules; insertion runs in a background Celery task.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$file = '/path/to/file.txt'; // \SplFileObject

try {
    $result = $apiInstance->importRulesCsv($domain_id, $workspace_id, $file);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->importRulesCsv: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **file** | **\SplFileObject****\SplFileObject**|  | |

### Return type

[**\FlowHunt\Model\LinkRuleImportStartResponse**](../Model/LinkRuleImportStartResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listLocales()`

```php
listLocales($domain_id, $workspace_id): \FlowHunt\Model\LinkLocalesResponse
```

List Locales

Return the connected shop's locales for the rule editor's dropdown.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->listLocales($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->listLocales: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\LinkLocalesResponse**](../Model/LinkLocalesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listPlacements()`

```php
listPlacements($domain_id, $workspace_id, $filter, $rule_id, $sort, $sort_order, $page, $page_size): \FlowHunt\Model\LinkPlacementListResponse
```

List Placements

Return one filtered page of the shop resources carrying links.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$filter = array('filter_example'); // string[]
$rule_id = 'rule_id_example'; // string
$sort = new \FlowHunt\Model\\FlowHunt\Model\LinkPlacementSort(); // \FlowHunt\Model\LinkPlacementSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\LinkRuleSortOrder(); // \FlowHunt\Model\LinkRuleSortOrder
$page = 1; // int
$page_size = 50; // int

try {
    $result = $apiInstance->listPlacements($domain_id, $workspace_id, $filter, $rule_id, $sort, $sort_order, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->listPlacements: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **rule_id** | **string**|  | [optional] |
| **sort** | [**\FlowHunt\Model\LinkPlacementSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\LinkRuleSortOrder**](../Model/.md)|  | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **page_size** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\LinkPlacementListResponse**](../Model/LinkPlacementListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listRules()`

```php
listRules($domain_id, $workspace_id, $filter, $sort, $sort_order, $page, $page_size): \FlowHunt\Model\LinkRuleListResponse
```

List Rules

Return one filtered page of a domain's link rules.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$filter = array('filter_example'); // string[]
$sort = new \FlowHunt\Model\\FlowHunt\Model\LinkRuleSort(); // \FlowHunt\Model\LinkRuleSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\LinkRuleSortOrder(); // \FlowHunt\Model\LinkRuleSortOrder
$page = 1; // int
$page_size = 50; // int

try {
    $result = $apiInstance->listRules($domain_id, $workspace_id, $filter, $sort, $sort_order, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->listRules: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **sort** | [**\FlowHunt\Model\LinkRuleSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\LinkRuleSortOrder**](../Model/.md)|  | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **page_size** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\LinkRuleListResponse**](../Model/LinkRuleListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listRuns()`

```php
listRuns($domain_id, $workspace_id, $filter, $started_after, $started_before, $sort, $sort_order, $page, $page_size): \FlowHunt\Model\LinkRunListResponse
```

List Runs

Return one filtered page of a domain's runs for the Runs tab.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$filter = array('filter_example'); // string[]
$started_after = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$started_before = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$sort = new \FlowHunt\Model\\FlowHunt\Model\LinkRunSort(); // \FlowHunt\Model\LinkRunSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\LinkRuleSortOrder(); // \FlowHunt\Model\LinkRuleSortOrder
$page = 1; // int
$page_size = 50; // int

try {
    $result = $apiInstance->listRuns($domain_id, $workspace_id, $filter, $started_after, $started_before, $sort, $sort_order, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->listRuns: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **started_after** | **\DateTime**|  | [optional] |
| **started_before** | **\DateTime**|  | [optional] |
| **sort** | [**\FlowHunt\Model\LinkRunSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\LinkRuleSortOrder**](../Model/.md)|  | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **page_size** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\LinkRunListResponse**](../Model/LinkRunListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listSuggestions()`

```php
listSuggestions($domain_id, $workspace_id, $filter, $rule_id, $sort, $sort_order, $page, $page_size): \FlowHunt\Model\LinkSuggestionListResponse
```

List Suggestions

Return one filtered page of the domain's generated link suggestions.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$filter = array('filter_example'); // string[]
$rule_id = 'rule_id_example'; // string
$sort = new \FlowHunt\Model\\FlowHunt\Model\LinkSuggestionSort(); // \FlowHunt\Model\LinkSuggestionSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\LinkRuleSortOrder(); // \FlowHunt\Model\LinkRuleSortOrder
$page = 1; // int
$page_size = 50; // int

try {
    $result = $apiInstance->listSuggestions($domain_id, $workspace_id, $filter, $rule_id, $sort, $sort_order, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->listSuggestions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **rule_id** | **string**|  | [optional] |
| **sort** | [**\FlowHunt\Model\LinkSuggestionSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\LinkRuleSortOrder**](../Model/.md)|  | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **page_size** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\LinkSuggestionListResponse**](../Model/LinkSuggestionListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `pauseRule()`

```php
pauseRule($domain_id, $rule_id, $workspace_id): \FlowHunt\Model\LinkRuleSchema
```

Pause Rule

Take one rule out of the next apply run.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$rule_id = 'rule_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->pauseRule($domain_id, $rule_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->pauseRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **rule_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\LinkRuleSchema**](../Model/LinkRuleSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `previewUrl()`

```php
previewUrl($domain_id, $url, $workspace_id): \FlowHunt\Model\LinkPreviewResponse
```

Preview Url

Return what the domain's rules would write on one page, without writing it.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$url = 'url_example'; // string | A page of this domain to read now
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->previewUrl($domain_id, $url, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->previewUrl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **url** | **string**| A page of this domain to read now | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\LinkPreviewResponse**](../Model/LinkPreviewResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `refreshPageSuggestions()`

```php
refreshPageSuggestions($domain_id, $workspace_id, $link_page_refresh_request): \FlowHunt\Model\LinkPageRefreshResponse
```

Refresh Page Suggestions

Queue one explicit page-scoped suggestion regeneration.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_page_refresh_request = new \FlowHunt\Model\LinkPageRefreshRequest(); // \FlowHunt\Model\LinkPageRefreshRequest

try {
    $result = $apiInstance->refreshPageSuggestions($domain_id, $workspace_id, $link_page_refresh_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->refreshPageSuggestions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **link_page_refresh_request** | [**\FlowHunt\Model\LinkPageRefreshRequest**](../Model/LinkPageRefreshRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkPageRefreshResponse**](../Model/LinkPageRefreshResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `removeAll()`

```php
removeAll($domain_id, $workspace_id): \FlowHunt\Model\Completed
```

Remove All

Queue a run that strips every link the module wrote.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->removeAll($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->removeAll: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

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

## `resumeRule()`

```php
resumeRule($domain_id, $rule_id, $workspace_id): \FlowHunt\Model\LinkRuleSchema
```

Resume Rule

Put one rule back into the next apply run.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$rule_id = 'rule_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->resumeRule($domain_id, $rule_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->resumeRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **rule_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\LinkRuleSchema**](../Model/LinkRuleSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setRulesLocaleBulk()`

```php
setRulesLocaleBulk($domain_id, $workspace_id, $link_rule_bulk_locale_request): \FlowHunt\Model\LinkRuleBulkResultResponse
```

Set Rules Locale Bulk

Change the locale on many rules at once, by id or by filter; a null locale means any language.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_rule_bulk_locale_request = new \FlowHunt\Model\LinkRuleBulkLocaleRequest(); // \FlowHunt\Model\LinkRuleBulkLocaleRequest

try {
    $result = $apiInstance->setRulesLocaleBulk($domain_id, $workspace_id, $link_rule_bulk_locale_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->setRulesLocaleBulk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **link_rule_bulk_locale_request** | [**\FlowHunt\Model\LinkRuleBulkLocaleRequest**](../Model/LinkRuleBulkLocaleRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkRuleBulkResultResponse**](../Model/LinkRuleBulkResultResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setRulesPriorityBulk()`

```php
setRulesPriorityBulk($domain_id, $workspace_id, $link_rule_bulk_priority_request): \FlowHunt\Model\LinkRuleBulkResultResponse
```

Set Rules Priority Bulk

Change the priority on many rules at once, by id or by filter.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_rule_bulk_priority_request = new \FlowHunt\Model\LinkRuleBulkPriorityRequest(); // \FlowHunt\Model\LinkRuleBulkPriorityRequest

try {
    $result = $apiInstance->setRulesPriorityBulk($domain_id, $workspace_id, $link_rule_bulk_priority_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->setRulesPriorityBulk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **link_rule_bulk_priority_request** | [**\FlowHunt\Model\LinkRuleBulkPriorityRequest**](../Model/LinkRuleBulkPriorityRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkRuleBulkResultResponse**](../Model/LinkRuleBulkResultResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setRulesStatusBulk()`

```php
setRulesStatusBulk($domain_id, $workspace_id, $link_rule_bulk_status_request): \FlowHunt\Model\LinkRuleBulkResultResponse
```

Set Rules Status Bulk

Pause or resume many rules at once, by id or by filter.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_rule_bulk_status_request = new \FlowHunt\Model\LinkRuleBulkStatusRequest(); // \FlowHunt\Model\LinkRuleBulkStatusRequest

try {
    $result = $apiInstance->setRulesStatusBulk($domain_id, $workspace_id, $link_rule_bulk_status_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->setRulesStatusBulk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **link_rule_bulk_status_request** | [**\FlowHunt\Model\LinkRuleBulkStatusRequest**](../Model/LinkRuleBulkStatusRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkRuleBulkResultResponse**](../Model/LinkRuleBulkResultResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setSuggestionsEnabledBulk()`

```php
setSuggestionsEnabledBulk($domain_id, $workspace_id, $link_suggestion_bulk_enabled_request): \FlowHunt\Model\LinkSuggestionBulkResultResponse
```

Set Suggestions Enabled Bulk

Enable or disable many suggestions at once, by id or by filter (POST so the id list or filter travels in the body).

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_suggestion_bulk_enabled_request = new \FlowHunt\Model\LinkSuggestionBulkEnabledRequest(); // \FlowHunt\Model\LinkSuggestionBulkEnabledRequest

try {
    $result = $apiInstance->setSuggestionsEnabledBulk($domain_id, $workspace_id, $link_suggestion_bulk_enabled_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->setSuggestionsEnabledBulk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **link_suggestion_bulk_enabled_request** | [**\FlowHunt\Model\LinkSuggestionBulkEnabledRequest**](../Model/LinkSuggestionBulkEnabledRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkSuggestionBulkResultResponse**](../Model/LinkSuggestionBulkResultResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateRule()`

```php
updateRule($domain_id, $rule_id, $workspace_id, $link_rule_update_request): \FlowHunt\Model\LinkRuleSchema
```

Update Rule

Change one rule's editable fields.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$rule_id = 'rule_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_rule_update_request = new \FlowHunt\Model\LinkRuleUpdateRequest(); // \FlowHunt\Model\LinkRuleUpdateRequest

try {
    $result = $apiInstance->updateRule($domain_id, $rule_id, $workspace_id, $link_rule_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->updateRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **rule_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **link_rule_update_request** | [**\FlowHunt\Model\LinkRuleUpdateRequest**](../Model/LinkRuleUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkRuleSchema**](../Model/LinkRuleSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateSettings()`

```php
updateSettings($domain_id, $workspace_id, $link_building_settings_update_request): \FlowHunt\Model\LinkBuildingSettingsResponse
```

Update Settings

Turn link building on or off and change the density policy.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkBuildingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_building_settings_update_request = new \FlowHunt\Model\LinkBuildingSettingsUpdateRequest(); // \FlowHunt\Model\LinkBuildingSettingsUpdateRequest

try {
    $result = $apiInstance->updateSettings($domain_id, $workspace_id, $link_building_settings_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkBuildingApi->updateSettings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **link_building_settings_update_request** | [**\FlowHunt\Model\LinkBuildingSettingsUpdateRequest**](../Model/LinkBuildingSettingsUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkBuildingSettingsResponse**](../Model/LinkBuildingSettingsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
