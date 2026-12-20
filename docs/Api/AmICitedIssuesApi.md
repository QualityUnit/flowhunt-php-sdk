# FlowHunt\AmICitedIssuesApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**listIssues()**](AmICitedIssuesApi.md#listIssues) | **GET** /v2/amicited/issues | List Issues |
| [**setIssueStatus()**](AmICitedIssuesApi.md#setIssueStatus) | **PATCH** /v2/amicited/issues/{issue_id} | Set Issue Status |
| [**startIssueScan()**](AmICitedIssuesApi.md#startIssueScan) | **POST** /v2/amicited/issues/scan | Start Issue Scan |
| [**turnOnWeeklyAgent()**](AmICitedIssuesApi.md#turnOnWeeklyAgent) | **POST** /v2/amicited/issues/weekly-agent | Turn On Weekly Agent |


## `listIssues()`

```php
listIssues($workspace_id, $domain_id): \FlowHunt\Model\AmICitedIssuesResponse
```

List Issues

Return one AmICited domain's issues, sorted for display.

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


$apiInstance = new FlowHunt\Api\AmICitedIssuesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->listIssues($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedIssuesApi->listIssues: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AmICitedIssuesResponse**](../Model/AmICitedIssuesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setIssueStatus()`

```php
setIssueStatus($issue_id, $workspace_id, $am_i_cited_issue_status_request): \FlowHunt\Model\AmICitedIssueResponse
```

Set Issue Status

Mark one issue open, done or dismissed, and link the chat working on it.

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


$apiInstance = new FlowHunt\Api\AmICitedIssuesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$issue_id = 'issue_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_issue_status_request = new \FlowHunt\Model\AmICitedIssueStatusRequest(); // \FlowHunt\Model\AmICitedIssueStatusRequest

try {
    $result = $apiInstance->setIssueStatus($issue_id, $workspace_id, $am_i_cited_issue_status_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedIssuesApi->setIssueStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **issue_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_issue_status_request** | [**\FlowHunt\Model\AmICitedIssueStatusRequest**](../Model/AmICitedIssueStatusRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedIssueResponse**](../Model/AmICitedIssueResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `startIssueScan()`

```php
startIssueScan($workspace_id, $am_i_cited_issue_scan_request): \FlowHunt\Model\AmICitedIssueScanResponse
```

Start Issue Scan

Start the first scan of a domain, or return the one already running.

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


$apiInstance = new FlowHunt\Api\AmICitedIssuesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_issue_scan_request = new \FlowHunt\Model\AmICitedIssueScanRequest(); // \FlowHunt\Model\AmICitedIssueScanRequest

try {
    $result = $apiInstance->startIssueScan($workspace_id, $am_i_cited_issue_scan_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedIssuesApi->startIssueScan: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_issue_scan_request** | [**\FlowHunt\Model\AmICitedIssueScanRequest**](../Model/AmICitedIssueScanRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedIssueScanResponse**](../Model/AmICitedIssueScanResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `turnOnWeeklyAgent()`

```php
turnOnWeeklyAgent($workspace_id, $am_i_cited_issue_weekly_agent_request): \FlowHunt\Model\AmICitedWeeklyAgentResponse
```

Turn On Weekly Agent

Create the domain's weekly content-plan agent, or return the existing one.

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


$apiInstance = new FlowHunt\Api\AmICitedIssuesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$am_i_cited_issue_weekly_agent_request = new \FlowHunt\Model\AmICitedIssueWeeklyAgentRequest(); // \FlowHunt\Model\AmICitedIssueWeeklyAgentRequest

try {
    $result = $apiInstance->turnOnWeeklyAgent($workspace_id, $am_i_cited_issue_weekly_agent_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedIssuesApi->turnOnWeeklyAgent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **am_i_cited_issue_weekly_agent_request** | [**\FlowHunt\Model\AmICitedIssueWeeklyAgentRequest**](../Model/AmICitedIssueWeeklyAgentRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AmICitedWeeklyAgentResponse**](../Model/AmICitedWeeklyAgentResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
