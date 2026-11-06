# FlowHunt\AmICitedGA4SettingsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createIdentitySpace()**](AmICitedGA4SettingsApi.md#createIdentitySpace) | **POST** /v2/amicited/identity-spaces | Create Identity Space |
| [**deleteIdentitySpace()**](AmICitedGA4SettingsApi.md#deleteIdentitySpace) | **DELETE** /v2/amicited/identity-spaces/{space_id} | Delete Identity Space |
| [**getGa4CleansingDiagnostics()**](AmICitedGA4SettingsApi.md#getGa4CleansingDiagnostics) | **GET** /v2/amicited/ga4-cleansing-rules/diagnostics | Get Ga4 Cleansing Diagnostics |
| [**getGa4CleansingRules()**](AmICitedGA4SettingsApi.md#getGa4CleansingRules) | **GET** /v2/amicited/ga4-cleansing-rules | Get Ga4 Cleansing Rules |
| [**getGa4Settings()**](AmICitedGA4SettingsApi.md#getGa4Settings) | **GET** /v2/amicited/ga4-settings | Get Ga4 Settings |
| [**getIdentitySpace()**](AmICitedGA4SettingsApi.md#getIdentitySpace) | **GET** /v2/amicited/identity-spaces/{space_id} | Get Identity Space |
| [**listIdentitySpaces()**](AmICitedGA4SettingsApi.md#listIdentitySpaces) | **GET** /v2/amicited/identity-spaces | List Identity Spaces |
| [**replaceGa4CleansingRules()**](AmICitedGA4SettingsApi.md#replaceGa4CleansingRules) | **PUT** /v2/amicited/ga4-cleansing-rules | Replace Ga4 Cleansing Rules |
| [**updateGa4Settings()**](AmICitedGA4SettingsApi.md#updateGa4Settings) | **PUT** /v2/amicited/ga4-settings | Update Ga4 Settings |
| [**updateIdentitySpace()**](AmICitedGA4SettingsApi.md#updateIdentitySpace) | **PATCH** /v2/amicited/identity-spaces/{space_id} | Update Identity Space |


## `createIdentitySpace()`

```php
createIdentitySpace($workspace_id, $am_i_cited_identity_space_upsert_request): \FlowHunt\Model\AmICitedIdentitySpaceResponse
```

Create Identity Space

Create a credit- and plan-gated identity space.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4SettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_identity_space_upsert_request = new \FlowHunt\Model\AmICitedIdentitySpaceUpsertRequest(); // \FlowHunt\Model\AmICitedIdentitySpaceUpsertRequest

try {
    $result = $apiInstance->createIdentitySpace($workspace_id, $am_i_cited_identity_space_upsert_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4SettingsApi->createIdentitySpace: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_identity_space_upsert_request** | [**\FlowHunt\Model\AmICitedIdentitySpaceUpsertRequest**](../Model/AmICitedIdentitySpaceUpsertRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedIdentitySpaceResponse**](../Model/AmICitedIdentitySpaceResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteIdentitySpace()`

```php
deleteIdentitySpace($space_id, $workspace_id): \FlowHunt\Model\AmICitedIdentitySpaceGenerationResponse
```

Delete Identity Space

Delete a space without a credit gate and return the effective generation.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4SettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$space_id = 'space_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->deleteIdentitySpace($space_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4SettingsApi->deleteIdentitySpace: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **space_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\AmICitedIdentitySpaceGenerationResponse**](../Model/AmICitedIdentitySpaceGenerationResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGa4CleansingDiagnostics()`

```php
getGa4CleansingDiagnostics($start_date, $end_date, $workspace_id, $domain_id): \FlowHunt\Model\AmICitedGA4CleansingDiagnosticsResponse
```

Get Ga4 Cleansing Diagnostics

Return excluded and quarantined events grouped by cleaning reason.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4SettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain scope

try {
    $result = $apiInstance->getGa4CleansingDiagnostics($start_date, $end_date, $workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4SettingsApi->getGa4CleansingDiagnostics: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain scope | |

### Return type

[**\FlowHunt\Model\AmICitedGA4CleansingDiagnosticsResponse**](../Model/AmICitedGA4CleansingDiagnosticsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGa4CleansingRules()`

```php
getGa4CleansingRules($workspace_id, $domain_id): \FlowHunt\Model\AmICitedGA4CleansingRulesResponse
```

Get Ga4 Cleansing Rules

Return all seven categories and their current configuration generation.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4SettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain scope

try {
    $result = $apiInstance->getGa4CleansingRules($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4SettingsApi->getGa4CleansingRules: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain scope | |

### Return type

[**\FlowHunt\Model\AmICitedGA4CleansingRulesResponse**](../Model/AmICitedGA4CleansingRulesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGa4Settings()`

```php
getGa4Settings($workspace_id, $domain_id): \FlowHunt\Model\AmICitedGA4SettingsResponse
```

Get Ga4 Settings

Return retention, attribution lookback, privacy, and stored volume.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4SettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Exact domain scope

try {
    $result = $apiInstance->getGa4Settings($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4SettingsApi->getGa4Settings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Exact domain scope | |

### Return type

[**\FlowHunt\Model\AmICitedGA4SettingsResponse**](../Model/AmICitedGA4SettingsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getIdentitySpace()`

```php
getIdentitySpace($space_id, $workspace_id): \FlowHunt\Model\AmICitedIdentitySpaceResponse
```

Get Identity Space

Return one identity space within the requested workspace.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4SettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$space_id = 'space_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getIdentitySpace($space_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4SettingsApi->getIdentitySpace: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **space_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\AmICitedIdentitySpaceResponse**](../Model/AmICitedIdentitySpaceResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listIdentitySpaces()`

```php
listIdentitySpaces($workspace_id): \FlowHunt\Model\AmICitedIdentitySpaceListResponse
```

List Identity Spaces

Return every declared identity space in the workspace.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4SettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->listIdentitySpaces($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4SettingsApi->listIdentitySpaces: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\AmICitedIdentitySpaceListResponse**](../Model/AmICitedIdentitySpaceListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `replaceGa4CleansingRules()`

```php
replaceGa4CleansingRules($workspace_id, $domain_id, $am_i_cited_ga4_cleansing_rules_replace_request): \FlowHunt\Model\AmICitedGA4CleansingRulesResponse
```

Replace Ga4 Cleansing Rules

Replace and publish the domain's complete ruleset in one save.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4SettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain scope
$am_i_cited_ga4_cleansing_rules_replace_request = new \FlowHunt\Model\AmICitedGA4CleansingRulesReplaceRequest(); // \FlowHunt\Model\AmICitedGA4CleansingRulesReplaceRequest

try {
    $result = $apiInstance->replaceGa4CleansingRules($workspace_id, $domain_id, $am_i_cited_ga4_cleansing_rules_replace_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4SettingsApi->replaceGa4CleansingRules: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain scope | |
| **am_i_cited_ga4_cleansing_rules_replace_request** | [**\FlowHunt\Model\AmICitedGA4CleansingRulesReplaceRequest**](../Model/AmICitedGA4CleansingRulesReplaceRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedGA4CleansingRulesResponse**](../Model/AmICitedGA4CleansingRulesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateGa4Settings()`

```php
updateGa4Settings($workspace_id, $domain_id, $am_i_cited_ga4_settings_update_request): \FlowHunt\Model\AmICitedGA4SettingsResponse
```

Update Ga4 Settings

Set GA4 retention and the domain's attribution lookback windows.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4SettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Exact domain scope
$am_i_cited_ga4_settings_update_request = new \FlowHunt\Model\AmICitedGA4SettingsUpdateRequest(); // \FlowHunt\Model\AmICitedGA4SettingsUpdateRequest

try {
    $result = $apiInstance->updateGa4Settings($workspace_id, $domain_id, $am_i_cited_ga4_settings_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4SettingsApi->updateGa4Settings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Exact domain scope | |
| **am_i_cited_ga4_settings_update_request** | [**\FlowHunt\Model\AmICitedGA4SettingsUpdateRequest**](../Model/AmICitedGA4SettingsUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedGA4SettingsResponse**](../Model/AmICitedGA4SettingsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateIdentitySpace()`

```php
updateIdentitySpace($space_id, $workspace_id, $am_i_cited_identity_space_upsert_request): \FlowHunt\Model\AmICitedIdentitySpaceResponse
```

Update Identity Space

Replace one identity space after its update credit gate.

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


$apiInstance = new FlowHunt\Api\AmICitedGA4SettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$space_id = 'space_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_identity_space_upsert_request = new \FlowHunt\Model\AmICitedIdentitySpaceUpsertRequest(); // \FlowHunt\Model\AmICitedIdentitySpaceUpsertRequest

try {
    $result = $apiInstance->updateIdentitySpace($space_id, $workspace_id, $am_i_cited_identity_space_upsert_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedGA4SettingsApi->updateIdentitySpace: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **space_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_identity_space_upsert_request** | [**\FlowHunt\Model\AmICitedIdentitySpaceUpsertRequest**](../Model/AmICitedIdentitySpaceUpsertRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedIdentitySpaceResponse**](../Model/AmICitedIdentitySpaceResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
