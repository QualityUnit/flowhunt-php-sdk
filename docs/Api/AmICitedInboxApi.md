# FlowHunt\AmICitedInboxApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getUnreadCount()**](AmICitedInboxApi.md#getUnreadCount) | **GET** /v2/amicited/inbox/unread-count | Get Unread Count |
| [**getWorkspaceUnreadCount()**](AmICitedInboxApi.md#getWorkspaceUnreadCount) | **GET** /v2/amicited/inbox/workspace/unread-count | Get Workspace Unread Count |
| [**listInboxEntries()**](AmICitedInboxApi.md#listInboxEntries) | **GET** /v2/amicited/inbox | List Inbox Entries |
| [**listWorkspaceInboxEntries()**](AmICitedInboxApi.md#listWorkspaceInboxEntries) | **GET** /v2/amicited/inbox/workspace | List Workspace Inbox Entries |
| [**markAmicitedInboxAllRead()**](AmICitedInboxApi.md#markAmicitedInboxAllRead) | **POST** /v2/amicited/inbox/read-all | Mark Amicited Inbox All Read |
| [**markAmicitedInboxEntryRead()**](AmICitedInboxApi.md#markAmicitedInboxEntryRead) | **POST** /v2/amicited/inbox/{entry_id}/read | Mark Amicited Inbox Entry Read |
| [**markKindsRead()**](AmICitedInboxApi.md#markKindsRead) | **POST** /v2/amicited/inbox/read-kinds | Mark Kinds Read |
| [**markWorkspaceAllRead()**](AmICitedInboxApi.md#markWorkspaceAllRead) | **POST** /v2/amicited/inbox/workspace/read-all | Mark Workspace All Read |


## `getUnreadCount()`

```php
getUnreadCount($workspace_id, $domain_id): \FlowHunt\Model\AmICitedInboxUnreadCountResponse
```

Get Unread Count

Return the unread notification count for one AmICited domain.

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


$apiInstance = new FlowHunt\Api\AmICitedInboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->getUnreadCount($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedInboxApi->getUnreadCount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AmICitedInboxUnreadCountResponse**](../Model/AmICitedInboxUnreadCountResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getWorkspaceUnreadCount()`

```php
getWorkspaceUnreadCount($workspace_id): \FlowHunt\Model\AmICitedInboxUnreadCountResponse
```

Get Workspace Unread Count

Return the unread notification count for an AmICited workspace.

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


$apiInstance = new FlowHunt\Api\AmICitedInboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getWorkspaceUnreadCount($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedInboxApi->getWorkspaceUnreadCount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\AmICitedInboxUnreadCountResponse**](../Model/AmICitedInboxUnreadCountResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listInboxEntries()`

```php
listInboxEntries($workspace_id, $domain_id, $status, $page, $page_size): \FlowHunt\Model\AmICitedInboxListResponse
```

List Inbox Entries

Return a filterable, paginated persistent notification feed.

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


$apiInstance = new FlowHunt\Api\AmICitedInboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$status = new \FlowHunt\Model\\FlowHunt\Model\InboxStatus(); // \FlowHunt\Model\InboxStatus | Notification status
$page = 1; // int | One-indexed page
$page_size = 50; // int | Entries per page

try {
    $result = $apiInstance->listInboxEntries($workspace_id, $domain_id, $status, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedInboxApi->listInboxEntries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **status** | [**\FlowHunt\Model\InboxStatus**](../Model/.md)| Notification status | [optional] |
| **page** | **int**| One-indexed page | [optional] [default to 1] |
| **page_size** | **int**| Entries per page | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AmICitedInboxListResponse**](../Model/AmICitedInboxListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listWorkspaceInboxEntries()`

```php
listWorkspaceInboxEntries($workspace_id, $status, $kind_prefix, $page, $page_size): \FlowHunt\Model\AmICitedInboxListResponse
```

List Workspace Inbox Entries

Return a filterable, paginated workspace notification feed.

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


$apiInstance = new FlowHunt\Api\AmICitedInboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$status = new \FlowHunt\Model\\FlowHunt\Model\InboxStatus(); // \FlowHunt\Model\InboxStatus | Notification status
$kind_prefix = 'kind_prefix_example'; // string | Comma-separated notification kind prefixes
$page = 1; // int | One-indexed page
$page_size = 50; // int | Entries per page

try {
    $result = $apiInstance->listWorkspaceInboxEntries($workspace_id, $status, $kind_prefix, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedInboxApi->listWorkspaceInboxEntries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **status** | [**\FlowHunt\Model\InboxStatus**](../Model/.md)| Notification status | [optional] |
| **kind_prefix** | **string**| Comma-separated notification kind prefixes | [optional] |
| **page** | **int**| One-indexed page | [optional] [default to 1] |
| **page_size** | **int**| Entries per page | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AmICitedInboxListResponse**](../Model/AmICitedInboxListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `markAmicitedInboxAllRead()`

```php
markAmicitedInboxAllRead($workspace_id, $domain_id): \FlowHunt\Model\Completed
```

Mark Amicited Inbox All Read

Mark every unread notification in the domain as read.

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


$apiInstance = new FlowHunt\Api\AmICitedInboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->markAmicitedInboxAllRead($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedInboxApi->markAmicitedInboxAllRead: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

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

## `markAmicitedInboxEntryRead()`

```php
markAmicitedInboxEntryRead($entry_id, $workspace_id, $domain_id): \FlowHunt\Model\AmICitedInboxEntryResponse
```

Mark Amicited Inbox Entry Read

Mark a persistent notification as read.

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


$apiInstance = new FlowHunt\Api\AmICitedInboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$entry_id = 'entry_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->markAmicitedInboxEntryRead($entry_id, $workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedInboxApi->markAmicitedInboxEntryRead: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **entry_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AmICitedInboxEntryResponse**](../Model/AmICitedInboxEntryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `markKindsRead()`

```php
markKindsRead($workspace_id, $domain_id, $kind): \FlowHunt\Model\Completed
```

Mark Kinds Read

Mark the domain's unread notifications of these kinds as read.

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


$apiInstance = new FlowHunt\Api\AmICitedInboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$kind = array(new \FlowHunt\Model\\FlowHunt\Model\InboxKind()); // \FlowHunt\Model\InboxKind[] | Notification kinds to mark read

try {
    $result = $apiInstance->markKindsRead($workspace_id, $domain_id, $kind);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedInboxApi->markKindsRead: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **kind** | [**\FlowHunt\Model\InboxKind[]**](../Model/\FlowHunt\Model\InboxKind.md)| Notification kinds to mark read | |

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

## `markWorkspaceAllRead()`

```php
markWorkspaceAllRead($workspace_id): \FlowHunt\Model\Completed
```

Mark Workspace All Read

Mark every unread notification in the workspace as read.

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


$apiInstance = new FlowHunt\Api\AmICitedInboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->markWorkspaceAllRead($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedInboxApi->markWorkspaceAllRead: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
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
