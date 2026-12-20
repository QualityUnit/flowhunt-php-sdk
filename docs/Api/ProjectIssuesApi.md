# FlowHunt\ProjectIssuesApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**addUserComment()**](ProjectIssuesApi.md#addUserComment) | **POST** /v2/projects/{project_id}/issues/{issue_id}/comments | Add User Comment |
| [**cancelAllIssues()**](ProjectIssuesApi.md#cancelAllIssues) | **POST** /v2/projects/{project_id}/issues/cancel-all | Cancel All Issues |
| [**cancelIssue()**](ProjectIssuesApi.md#cancelIssue) | **POST** /v2/projects/{project_id}/issues/{issue_id}/cancel | Cancel Issue |
| [**createProjectIssue()**](ProjectIssuesApi.md#createProjectIssue) | **POST** /v2/projects/{project_id}/issues/create | Create Project Issue |
| [**deleteIssue()**](ProjectIssuesApi.md#deleteIssue) | **DELETE** /v2/projects/{project_id}/issues/{issue_id} | Delete Issue |
| [**deleteIssuesByStatus()**](ProjectIssuesApi.md#deleteIssuesByStatus) | **DELETE** /v2/projects/{project_id}/issues/by-status/{status} | Delete Issues By Status |
| [**dispatchIssue()**](ProjectIssuesApi.md#dispatchIssue) | **POST** /v2/projects/{project_id}/issues/{issue_id}/dispatch | Dispatch Issue |
| [**getProjectIssue()**](ProjectIssuesApi.md#getProjectIssue) | **GET** /v2/projects/{project_id}/issues/{issue_id} | Get Project Issue |
| [**reopenIssuesByStatus()**](ProjectIssuesApi.md#reopenIssuesByStatus) | **POST** /v2/projects/{project_id}/issues/by-status/{status}/reopen | Reopen Issues By Status |
| [**searchProjectIssues()**](ProjectIssuesApi.md#searchProjectIssues) | **POST** /v2/projects/{project_id}/issues/ | Search Project Issues |
| [**updateProjectIssue()**](ProjectIssuesApi.md#updateProjectIssue) | **PUT** /v2/projects/{project_id}/issues/{issue_id} | Update Project Issue |
| [**uploadArtefact()**](ProjectIssuesApi.md#uploadArtefact) | **POST** /v2/projects/{project_id}/issues/{issue_id}/artefacts | Upload Artefact |


## `addUserComment()`

```php
addUserComment($project_id, $issue_id, $workspace_id, $project_issue_comment_create): \FlowHunt\Model\ProjectIssueResponse
```

Add User Comment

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


$apiInstance = new FlowHunt\Api\ProjectIssuesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 'project_id_example'; // string
$issue_id = 'issue_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$project_issue_comment_create = new \FlowHunt\Model\ProjectIssueCommentCreate(); // \FlowHunt\Model\ProjectIssueCommentCreate

try {
    $result = $apiInstance->addUserComment($project_id, $issue_id, $workspace_id, $project_issue_comment_create);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProjectIssuesApi->addUserComment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **string**|  | |
| **issue_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **project_issue_comment_create** | [**\FlowHunt\Model\ProjectIssueCommentCreate**](../Model/ProjectIssueCommentCreate.md)|  | |

### Return type

[**\FlowHunt\Model\ProjectIssueResponse**](../Model/ProjectIssueResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `cancelAllIssues()`

```php
cancelAllIssues($project_id, $workspace_id): \FlowHunt\Model\Completed
```

Cancel All Issues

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


$apiInstance = new FlowHunt\Api\ProjectIssuesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 'project_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->cancelAllIssues($project_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProjectIssuesApi->cancelAllIssues: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **string**|  | |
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

## `cancelIssue()`

```php
cancelIssue($project_id, $issue_id, $workspace_id): \FlowHunt\Model\ProjectIssueResponse
```

Cancel Issue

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


$apiInstance = new FlowHunt\Api\ProjectIssuesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 'project_id_example'; // string
$issue_id = 'issue_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->cancelIssue($project_id, $issue_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProjectIssuesApi->cancelIssue: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **string**|  | |
| **issue_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\ProjectIssueResponse**](../Model/ProjectIssueResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createProjectIssue()`

```php
createProjectIssue($project_id, $workspace_id, $project_issue_create): \FlowHunt\Model\ProjectIssueResponse
```

Create Project Issue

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


$apiInstance = new FlowHunt\Api\ProjectIssuesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 'project_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$project_issue_create = new \FlowHunt\Model\ProjectIssueCreate(); // \FlowHunt\Model\ProjectIssueCreate

try {
    $result = $apiInstance->createProjectIssue($project_id, $workspace_id, $project_issue_create);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProjectIssuesApi->createProjectIssue: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **project_issue_create** | [**\FlowHunt\Model\ProjectIssueCreate**](../Model/ProjectIssueCreate.md)|  | |

### Return type

[**\FlowHunt\Model\ProjectIssueResponse**](../Model/ProjectIssueResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteIssue()`

```php
deleteIssue($project_id, $issue_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Issue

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


$apiInstance = new FlowHunt\Api\ProjectIssuesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 'project_id_example'; // string
$issue_id = 'issue_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->deleteIssue($project_id, $issue_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProjectIssuesApi->deleteIssue: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **string**|  | |
| **issue_id** | **string**|  | |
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

## `deleteIssuesByStatus()`

```php
deleteIssuesByStatus($project_id, $status, $workspace_id): \FlowHunt\Model\ProjectIssueBulkDeleteResponse
```

Delete Issues By Status

Delete every issue with the given status in a project (kanban per-column \"delete all\"). Two-segment path so it never collides with the single-issue ``DELETE /{issue_id}`` route. The service rejects an unknown ``status`` with a 400 and stops in-flight work for the ``in_progress`` column before deleting.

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


$apiInstance = new FlowHunt\Api\ProjectIssuesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 'project_id_example'; // string
$status = 'status_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->deleteIssuesByStatus($project_id, $status, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProjectIssuesApi->deleteIssuesByStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **string**|  | |
| **status** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\ProjectIssueBulkDeleteResponse**](../Model/ProjectIssueBulkDeleteResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `dispatchIssue()`

```php
dispatchIssue($project_id, $issue_id, $workspace_id): \FlowHunt\Model\Completed
```

Dispatch Issue

Trigger dispatch for an issue created with ``defer_dispatch=true``.  The client calls this after its attachment uploads settle, so the agent's prompt includes the attachments instead of racing them. Idempotent — safe even if the 60s beat already dispatched the issue.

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


$apiInstance = new FlowHunt\Api\ProjectIssuesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 'project_id_example'; // string
$issue_id = 'issue_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->dispatchIssue($project_id, $issue_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProjectIssuesApi->dispatchIssue: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **string**|  | |
| **issue_id** | **string**|  | |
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

## `getProjectIssue()`

```php
getProjectIssue($project_id, $issue_id, $workspace_id): \FlowHunt\Model\ProjectIssueResponse
```

Get Project Issue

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


$apiInstance = new FlowHunt\Api\ProjectIssuesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 'project_id_example'; // string
$issue_id = 'issue_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getProjectIssue($project_id, $issue_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProjectIssuesApi->getProjectIssue: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **string**|  | |
| **issue_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\ProjectIssueResponse**](../Model/ProjectIssueResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `reopenIssuesByStatus()`

```php
reopenIssuesByStatus($project_id, $status, $workspace_id): \FlowHunt\Model\ProjectIssueBulkReopenResponse
```

Reopen Issues By Status

Reopen every issue with the given status in a project (kanban per-column \"reopen all\" on Done / Failed / Human Input Needed). Flips status→open and clears next_run so the periodic dispatcher picks the batch up immediately. The service rejects a status outside {done, failed, human_input_needed} with a 400.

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


$apiInstance = new FlowHunt\Api\ProjectIssuesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 'project_id_example'; // string
$status = 'status_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->reopenIssuesByStatus($project_id, $status, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProjectIssuesApi->reopenIssuesByStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **string**|  | |
| **status** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\ProjectIssueBulkReopenResponse**](../Model/ProjectIssueBulkReopenResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchProjectIssues()`

```php
searchProjectIssues($project_id, $workspace_id, $project_issue_search_request): \FlowHunt\Model\ProjectIssueSearchResponse
```

Search Project Issues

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


$apiInstance = new FlowHunt\Api\ProjectIssuesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 'project_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$project_issue_search_request = new \FlowHunt\Model\ProjectIssueSearchRequest(); // \FlowHunt\Model\ProjectIssueSearchRequest

try {
    $result = $apiInstance->searchProjectIssues($project_id, $workspace_id, $project_issue_search_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProjectIssuesApi->searchProjectIssues: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **project_issue_search_request** | [**\FlowHunt\Model\ProjectIssueSearchRequest**](../Model/ProjectIssueSearchRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ProjectIssueSearchResponse**](../Model/ProjectIssueSearchResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateProjectIssue()`

```php
updateProjectIssue($project_id, $issue_id, $workspace_id, $project_issue_update): \FlowHunt\Model\ProjectIssueResponse
```

Update Project Issue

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


$apiInstance = new FlowHunt\Api\ProjectIssuesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 'project_id_example'; // string
$issue_id = 'issue_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$project_issue_update = new \FlowHunt\Model\ProjectIssueUpdate(); // \FlowHunt\Model\ProjectIssueUpdate

try {
    $result = $apiInstance->updateProjectIssue($project_id, $issue_id, $workspace_id, $project_issue_update);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProjectIssuesApi->updateProjectIssue: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **string**|  | |
| **issue_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **project_issue_update** | [**\FlowHunt\Model\ProjectIssueUpdate**](../Model/ProjectIssueUpdate.md)|  | |

### Return type

[**\FlowHunt\Model\ProjectIssueResponse**](../Model/ProjectIssueResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `uploadArtefact()`

```php
uploadArtefact($project_id, $issue_id, $workspace_id, $file, $caption): \FlowHunt\Model\ProjectIssueCommentArtefactResponse
```

Upload Artefact

Attach a file to an issue.  Multipart fields: - ``file``: the file bytes (+ filename + content_type from the   multipart envelope). - ``caption`` (optional): text shown above the artefact card.  Returns the created artefact's metadata so the caller can render the attached file without re-fetching the issue.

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


$apiInstance = new FlowHunt\Api\ProjectIssuesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project_id = 'project_id_example'; // string
$issue_id = 'issue_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$file = '/path/to/file.txt'; // \SplFileObject | The file to attach
$caption = 'caption_example'; // string

try {
    $result = $apiInstance->uploadArtefact($project_id, $issue_id, $workspace_id, $file, $caption);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProjectIssuesApi->uploadArtefact: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project_id** | **string**|  | |
| **issue_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **file** | **\SplFileObject****\SplFileObject**| The file to attach | |
| **caption** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\ProjectIssueCommentArtefactResponse**](../Model/ProjectIssueCommentArtefactResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
