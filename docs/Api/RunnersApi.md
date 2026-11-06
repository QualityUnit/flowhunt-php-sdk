# FlowHunt\RunnersApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**deleteRunner()**](RunnersApi.md#deleteRunner) | **DELETE** /v2/runners/{runner_id} | Delete Runner |
| [**listRunners()**](RunnersApi.md#listRunners) | **GET** /v2/runners/ | List Runners |
| [**registerRunner()**](RunnersApi.md#registerRunner) | **POST** /v2/runners/register | Register Runner |
| [**runnerActivityEvent()**](RunnersApi.md#runnerActivityEvent) | **POST** /v2/runners/{runner_id}/tasks/{issue_id}/event | Runner Activity Event |
| [**runnerClaim()**](RunnersApi.md#runnerClaim) | **POST** /v2/runners/{runner_id}/claim | Runner Claim |
| [**runnerHeartbeat()**](RunnersApi.md#runnerHeartbeat) | **POST** /v2/runners/{runner_id}/heartbeat | Runner Heartbeat |
| [**runnerLog()**](RunnersApi.md#runnerLog) | **POST** /v2/runners/{runner_id}/tasks/{issue_id}/log | Runner Log |
| [**runnerResult()**](RunnersApi.md#runnerResult) | **POST** /v2/runners/{runner_id}/tasks/{issue_id}/result | Runner Result |


## `deleteRunner()`

```php
deleteRunner($runner_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Runner

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\RunnersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$runner_id = 'runner_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->deleteRunner($runner_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling RunnersApi->deleteRunner: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **runner_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\Completed**](../Model/Completed.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listRunners()`

```php
listRunners($workspace_id): \FlowHunt\Model\RunnerListResponse
```

List Runners

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\RunnersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->listRunners($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling RunnersApi->listRunners: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\RunnerListResponse**](../Model/RunnerListResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `registerRunner()`

```php
registerRunner($workspace_id, $runner_register_request): \FlowHunt\Model\RunnerRegisterResponse
```

Register Runner

Bootstrap a new runner.  The daemon first completes a normal PKCE login (`/v2/auth/oauth/_*`) and arrives here holding a user-scoped Bearer token. This endpoint creates the runner row, issues a fresh OAuth2 token pair tagged with the new `runner_id`, **revokes the bootstrap token**, and returns the runner-scoped pair. The daemon overwrites its on-disk config with those tokens and uses them for every subsequent call.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\RunnersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$runner_register_request = new \FlowHunt\Model\RunnerRegisterRequest(); // \FlowHunt\Model\RunnerRegisterRequest

try {
    $result = $apiInstance->registerRunner($workspace_id, $runner_register_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling RunnersApi->registerRunner: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **runner_register_request** | [**\FlowHunt\Model\RunnerRegisterRequest**](../Model/RunnerRegisterRequest.md)|  | |

### Return type

[**\FlowHunt\Model\RunnerRegisterResponse**](../Model/RunnerRegisterResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `runnerActivityEvent()`

```php
runnerActivityEvent($runner_id, $issue_id, $runner_activity_event_request)
```

Runner Activity Event

Stream a tool-call / thinking activity event into the run transcript.  Unlike `/log`, these carry no issue-thread value, so they are recorded only as flow_events for the Runs-tab timeline + transcript (#6375 Tier 2), not as issue comments. Uses its OWN rate-limit bucket (not `log`'s) so the ~10x-higher activity volume can't starve the human-readable comment thread that `/log` feeds; refreshes the same stall watchdog so a tool-heavy run with little prose isn't reaped.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\RunnersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$runner_id = 'runner_id_example'; // string
$issue_id = 'issue_id_example'; // string
$runner_activity_event_request = new \FlowHunt\Model\RunnerActivityEventRequest(); // \FlowHunt\Model\RunnerActivityEventRequest

try {
    $apiInstance->runnerActivityEvent($runner_id, $issue_id, $runner_activity_event_request);
} catch (Exception $e) {
    echo 'Exception when calling RunnersApi->runnerActivityEvent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **runner_id** | **string**|  | |
| **issue_id** | **string**|  | |
| **runner_activity_event_request** | [**\FlowHunt\Model\RunnerActivityEventRequest**](../Model/RunnerActivityEventRequest.md)|  | |

### Return type

void (empty response body)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `runnerClaim()`

```php
runnerClaim($runner_id): \FlowHunt\Model\RunnerClaimResponse
```

Runner Claim

Short-poll: pop one task off this runner's Redis queue.  Returns 204 No Content when the queue is empty (daemons sleep ~5s between polls). When a task is returned, the daemon is responsible for eventually calling `/result` — there is no per-task lease, so a runner crash mid-task results in the task being reaped by the stalled-task watchdog rather than re-claimed.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\RunnersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$runner_id = 'runner_id_example'; // string

try {
    $result = $apiInstance->runnerClaim($runner_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling RunnersApi->runnerClaim: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **runner_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\RunnerClaimResponse**](../Model/RunnerClaimResponse.md)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `runnerHeartbeat()`

```php
runnerHeartbeat($runner_id, $runner_heartbeat_request)
```

Runner Heartbeat

Daemon liveness ping. Refreshes `runners.last_seen_at` so the picker UI can grey out runners that haven't checked in recently.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\RunnersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$runner_id = 'runner_id_example'; // string
$runner_heartbeat_request = new \FlowHunt\Model\RunnerHeartbeatRequest(); // \FlowHunt\Model\RunnerHeartbeatRequest

try {
    $apiInstance->runnerHeartbeat($runner_id, $runner_heartbeat_request);
} catch (Exception $e) {
    echo 'Exception when calling RunnersApi->runnerHeartbeat: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **runner_id** | **string**|  | |
| **runner_heartbeat_request** | [**\FlowHunt\Model\RunnerHeartbeatRequest**](../Model/RunnerHeartbeatRequest.md)|  | |

### Return type

void (empty response body)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `runnerLog()`

```php
runnerLog($runner_id, $issue_id, $runner_log_request)
```

Runner Log

Append a `runner_log`-typed comment AND refresh the stall watchdog.  The issue is looked up by `issue_id` alone (without workspace_id) on purpose — workspace lookup would require an extra round-trip and the `runner_id` check on the bearer token already constrains the caller to their own workspace via the runners table.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\RunnersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$runner_id = 'runner_id_example'; // string
$issue_id = 'issue_id_example'; // string
$runner_log_request = new \FlowHunt\Model\RunnerLogRequest(); // \FlowHunt\Model\RunnerLogRequest

try {
    $apiInstance->runnerLog($runner_id, $issue_id, $runner_log_request);
} catch (Exception $e) {
    echo 'Exception when calling RunnersApi->runnerLog: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **runner_id** | **string**|  | |
| **issue_id** | **string**|  | |
| **runner_log_request** | [**\FlowHunt\Model\RunnerLogRequest**](../Model/RunnerLogRequest.md)|  | |

### Return type

void (empty response body)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `runnerResult()`

```php
runnerResult($runner_id, $issue_id, $runner_result_request)
```

Runner Result

Terminal report from the runner. Flips status, appends summary.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\RunnersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$runner_id = 'runner_id_example'; // string
$issue_id = 'issue_id_example'; // string
$runner_result_request = new \FlowHunt\Model\RunnerResultRequest(); // \FlowHunt\Model\RunnerResultRequest

try {
    $apiInstance->runnerResult($runner_id, $issue_id, $runner_result_request);
} catch (Exception $e) {
    echo 'Exception when calling RunnersApi->runnerResult: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **runner_id** | **string**|  | |
| **issue_id** | **string**|  | |
| **runner_result_request** | [**\FlowHunt\Model\RunnerResultRequest**](../Model/RunnerResultRequest.md)|  | |

### Return type

void (empty response body)

### Authorization

[HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
