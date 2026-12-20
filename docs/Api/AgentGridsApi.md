# FlowHunt\AgentGridsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**bulkDeleteAgentGridRows()**](AgentGridsApi.md#bulkDeleteAgentGridRows) | **POST** /v2/agent_grids/{agent_grid_id}/rows/bulk-delete | Bulk-delete rows |
| [**createAgentGrid()**](AgentGridsApi.md#createAgentGrid) | **POST** /v2/agent_grids/ | Create a Flow Table |
| [**deleteAgentGrid()**](AgentGridsApi.md#deleteAgentGrid) | **DELETE** /v2/agent_grids/{agent_grid_id} | Delete a Flow Table |
| [**deleteAgentGridRow()**](AgentGridsApi.md#deleteAgentGridRow) | **DELETE** /v2/agent_grids/{agent_grid_id}/rows/{row_id} | Delete a row |
| [**getAgentGrid()**](AgentGridsApi.md#getAgentGrid) | **GET** /v2/agent_grids/{agent_grid_id} | Get a Flow Table |
| [**getAgentGridCsvExportStatus()**](AgentGridsApi.md#getAgentGridCsvExportStatus) | **GET** /v2/agent_grids/{agent_grid_id}/export-csv/{task_id} | Poll async CSV export status |
| [**getImportStatus()**](AgentGridsApi.md#getImportStatus) | **GET** /v2/agent_grids/{agent_grid_id}/import-status/{import_id} | Get import status |
| [**importAgentGridCsv()**](AgentGridsApi.md#importAgentGridCsv) | **POST** /v2/agent_grids/{agent_grid_id}/import-csv | Import CSV |
| [**insertRow()**](AgentGridsApi.md#insertRow) | **POST** /v2/agent_grids/{agent_grid_id}/rows | Insert a row |
| [**insertRowsBulk()**](AgentGridsApi.md#insertRowsBulk) | **POST** /v2/agent_grids/{agent_grid_id}/rows/bulk | Bulk insert rows |
| [**listAgentGrids()**](AgentGridsApi.md#listAgentGrids) | **GET** /v2/agent_grids/ | List all Flow Tables |
| [**searchAgentGrids()**](AgentGridsApi.md#searchAgentGrids) | **POST** /v2/agent_grids/search | Search Flow Tables |
| [**searchRows()**](AgentGridsApi.md#searchRows) | **POST** /v2/agent_grids/{agent_grid_id}/search | Search rows |
| [**startAgentGridCsvExport()**](AgentGridsApi.md#startAgentGridCsvExport) | **POST** /v2/agent_grids/{agent_grid_id}/export-csv | Start async CSV export |
| [**updateAgentGrid()**](AgentGridsApi.md#updateAgentGrid) | **PUT** /v2/agent_grids/{agent_grid_id} | Update a Flow Table |
| [**updateAgentGridRow()**](AgentGridsApi.md#updateAgentGridRow) | **PUT** /v2/agent_grids/{agent_grid_id}/rows/{row_id} | Update a row |


## `bulkDeleteAgentGridRows()`

```php
bulkDeleteAgentGridRows($agent_grid_id, $workspace_id, $agent_grid_rows_bulk_delete_request): \FlowHunt\Model\AgentGridBulkDeleteResponse
```

Bulk-delete rows

Deletes multiple rows from the Flow Table. Accepts either an explicit ``row_ids`` list (max 1000) or a ``filters`` contract matching the search endpoint — exactly one of the two is required. A single call processes at most a fixed number of matched rows; if the filter matches more, the surplus rows remain in the table.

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


$apiInstance = new FlowHunt\Api\AgentGridsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agent_grid_id = 'agent_grid_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$agent_grid_rows_bulk_delete_request = new \FlowHunt\Model\AgentGridRowsBulkDeleteRequest(); // \FlowHunt\Model\AgentGridRowsBulkDeleteRequest

try {
    $result = $apiInstance->bulkDeleteAgentGridRows($agent_grid_id, $workspace_id, $agent_grid_rows_bulk_delete_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgentGridsApi->bulkDeleteAgentGridRows: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agent_grid_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **agent_grid_rows_bulk_delete_request** | [**\FlowHunt\Model\AgentGridRowsBulkDeleteRequest**](../Model/AgentGridRowsBulkDeleteRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AgentGridBulkDeleteResponse**](../Model/AgentGridBulkDeleteResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createAgentGrid()`

```php
createAgentGrid($workspace_id, $agent_grid_create_request): \FlowHunt\Model\AgentGridResponse
```

Create a Flow Table

Creates a new Flow Table with the specified schema.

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


$apiInstance = new FlowHunt\Api\AgentGridsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$agent_grid_create_request = new \FlowHunt\Model\AgentGridCreateRequest(); // \FlowHunt\Model\AgentGridCreateRequest

try {
    $result = $apiInstance->createAgentGrid($workspace_id, $agent_grid_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgentGridsApi->createAgentGrid: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **agent_grid_create_request** | [**\FlowHunt\Model\AgentGridCreateRequest**](../Model/AgentGridCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AgentGridResponse**](../Model/AgentGridResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteAgentGrid()`

```php
deleteAgentGrid($agent_grid_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete a Flow Table

Deletes a Flow Table and all its data.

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


$apiInstance = new FlowHunt\Api\AgentGridsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agent_grid_id = 'agent_grid_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->deleteAgentGrid($agent_grid_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgentGridsApi->deleteAgentGrid: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agent_grid_id** | **string**|  | |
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

## `deleteAgentGridRow()`

```php
deleteAgentGridRow($agent_grid_id, $row_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete a row

Deletes a single row from the Flow Table.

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


$apiInstance = new FlowHunt\Api\AgentGridsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agent_grid_id = 'agent_grid_id_example'; // string
$row_id = 'row_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->deleteAgentGridRow($agent_grid_id, $row_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgentGridsApi->deleteAgentGridRow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agent_grid_id** | **string**|  | |
| **row_id** | **string**|  | |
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

## `getAgentGrid()`

```php
getAgentGrid($agent_grid_id, $workspace_id): \FlowHunt\Model\AgentGridResponse
```

Get a Flow Table

Returns details of a specific Flow Table by ID.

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


$apiInstance = new FlowHunt\Api\AgentGridsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agent_grid_id = 'agent_grid_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getAgentGrid($agent_grid_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgentGridsApi->getAgentGrid: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agent_grid_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\AgentGridResponse**](../Model/AgentGridResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAgentGridCsvExportStatus()`

```php
getAgentGridCsvExportStatus($agent_grid_id, $task_id, $workspace_id): \FlowHunt\Model\TaskResponse
```

Poll async CSV export status

Poll the status of an async CSV export task. On SUCCESS the ``result`` field carries a public URL to the generated CSV.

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


$apiInstance = new FlowHunt\Api\AgentGridsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agent_grid_id = 'agent_grid_id_example'; // string
$task_id = 'task_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getAgentGridCsvExportStatus($agent_grid_id, $task_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgentGridsApi->getAgentGridCsvExportStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agent_grid_id** | **string**|  | |
| **task_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\TaskResponse**](../Model/TaskResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getImportStatus()`

```php
getImportStatus($agent_grid_id, $import_id, $workspace_id): \FlowHunt\Model\AgentGridImportStatusResponse
```

Get import status

Poll for the status of a CSV import. Returns progress, errors, and completion status.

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


$apiInstance = new FlowHunt\Api\AgentGridsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agent_grid_id = 'agent_grid_id_example'; // string
$import_id = 'import_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getImportStatus($agent_grid_id, $import_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgentGridsApi->getImportStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agent_grid_id** | **string**|  | |
| **import_id** | **string**|  | |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\AgentGridImportStatusResponse**](../Model/AgentGridImportStatusResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `importAgentGridCsv()`

```php
importAgentGridCsv($agent_grid_id, $workspace_id, $file): \FlowHunt\Model\AgentGridImportStartResponse
```

Import CSV

Start importing rows from a CSV file. The import runs asynchronously. Use the returned import_id to poll for status.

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


$apiInstance = new FlowHunt\Api\AgentGridsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agent_grid_id = 'agent_grid_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$file = '/path/to/file.txt'; // \SplFileObject | CSV file to import

try {
    $result = $apiInstance->importAgentGridCsv($agent_grid_id, $workspace_id, $file);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgentGridsApi->importAgentGridCsv: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agent_grid_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **file** | **\SplFileObject****\SplFileObject**| CSV file to import | |

### Return type

[**\FlowHunt\Model\AgentGridImportStartResponse**](../Model/AgentGridImportStartResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertRow()`

```php
insertRow($agent_grid_id, $workspace_id, $agent_grid_row_insert_request): \FlowHunt\Model\AgentGridRowInsertResponse
```

Insert a row

Inserts a single row into the Flow Table.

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


$apiInstance = new FlowHunt\Api\AgentGridsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agent_grid_id = 'agent_grid_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$agent_grid_row_insert_request = new \FlowHunt\Model\AgentGridRowInsertRequest(); // \FlowHunt\Model\AgentGridRowInsertRequest

try {
    $result = $apiInstance->insertRow($agent_grid_id, $workspace_id, $agent_grid_row_insert_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgentGridsApi->insertRow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agent_grid_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **agent_grid_row_insert_request** | [**\FlowHunt\Model\AgentGridRowInsertRequest**](../Model/AgentGridRowInsertRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AgentGridRowInsertResponse**](../Model/AgentGridRowInsertResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `insertRowsBulk()`

```php
insertRowsBulk($agent_grid_id, $workspace_id, $agent_grid_rows_bulk_insert_request): \FlowHunt\Model\AgentGridBulkInsertResponse
```

Bulk insert rows

Inserts multiple rows into the Flow Table.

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


$apiInstance = new FlowHunt\Api\AgentGridsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agent_grid_id = 'agent_grid_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$agent_grid_rows_bulk_insert_request = new \FlowHunt\Model\AgentGridRowsBulkInsertRequest(); // \FlowHunt\Model\AgentGridRowsBulkInsertRequest

try {
    $result = $apiInstance->insertRowsBulk($agent_grid_id, $workspace_id, $agent_grid_rows_bulk_insert_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgentGridsApi->insertRowsBulk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agent_grid_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **agent_grid_rows_bulk_insert_request** | [**\FlowHunt\Model\AgentGridRowsBulkInsertRequest**](../Model/AgentGridRowsBulkInsertRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AgentGridBulkInsertResponse**](../Model/AgentGridBulkInsertResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAgentGrids()`

```php
listAgentGrids($workspace_id): \FlowHunt\Model\AgentGridResponse[]
```

List all Flow Tables

Returns a list of all Flow Tables (Agent Grids) for the workspace.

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


$apiInstance = new FlowHunt\Api\AgentGridsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->listAgentGrids($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgentGridsApi->listAgentGrids: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |

### Return type

[**\FlowHunt\Model\AgentGridResponse[]**](../Model/AgentGridResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchAgentGrids()`

```php
searchAgentGrids($workspace_id, $agent_grid_search_list_request): \FlowHunt\Model\AgentGridResponse[]
```

Search Flow Tables

Returns Flow Tables (Agent Grids) for the workspace, optionally filtered by a case-insensitive substring match on name or description. An empty body returns the full list.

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


$apiInstance = new FlowHunt\Api\AgentGridsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$agent_grid_search_list_request = new \FlowHunt\Model\AgentGridSearchListRequest(); // \FlowHunt\Model\AgentGridSearchListRequest

try {
    $result = $apiInstance->searchAgentGrids($workspace_id, $agent_grid_search_list_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgentGridsApi->searchAgentGrids: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **agent_grid_search_list_request** | [**\FlowHunt\Model\AgentGridSearchListRequest**](../Model/AgentGridSearchListRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AgentGridResponse[]**](../Model/AgentGridResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchRows()`

```php
searchRows($agent_grid_id, $workspace_id, $agent_grid_search_request): \FlowHunt\Model\AgentGridSearchResponse
```

Search rows

Search rows in the Flow Table using full-text search.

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


$apiInstance = new FlowHunt\Api\AgentGridsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agent_grid_id = 'agent_grid_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$agent_grid_search_request = new \FlowHunt\Model\AgentGridSearchRequest(); // \FlowHunt\Model\AgentGridSearchRequest

try {
    $result = $apiInstance->searchRows($agent_grid_id, $workspace_id, $agent_grid_search_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgentGridsApi->searchRows: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agent_grid_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **agent_grid_search_request** | [**\FlowHunt\Model\AgentGridSearchRequest**](../Model/AgentGridSearchRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AgentGridSearchResponse**](../Model/AgentGridSearchResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `startAgentGridCsvExport()`

```php
startAgentGridCsvExport($agent_grid_id, $workspace_id, $agent_grid_export_csv_request): \FlowHunt\Model\TaskResponse
```

Start async CSV export

Kick off an async CSV export of the Flow Table's rows honoring the active filter contract. Returns a task ID; poll ``GET /export-csv/{task_id}`` for the presigned download URL. Column order follows the grid's schema_definition so the export round-trips through Import CSV. Capped at 100,000 rows.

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


$apiInstance = new FlowHunt\Api\AgentGridsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agent_grid_id = 'agent_grid_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$agent_grid_export_csv_request = new \FlowHunt\Model\AgentGridExportCsvRequest(); // \FlowHunt\Model\AgentGridExportCsvRequest

try {
    $result = $apiInstance->startAgentGridCsvExport($agent_grid_id, $workspace_id, $agent_grid_export_csv_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgentGridsApi->startAgentGridCsvExport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agent_grid_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **agent_grid_export_csv_request** | [**\FlowHunt\Model\AgentGridExportCsvRequest**](../Model/AgentGridExportCsvRequest.md)|  | |

### Return type

[**\FlowHunt\Model\TaskResponse**](../Model/TaskResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateAgentGrid()`

```php
updateAgentGrid($agent_grid_id, $workspace_id, $agent_grid_update_request): \FlowHunt\Model\AgentGridResponse
```

Update a Flow Table

Updates a Flow Table's name and/or description. Both body fields are optional; only the provided fields are applied. The schema itself is immutable after creation.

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


$apiInstance = new FlowHunt\Api\AgentGridsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agent_grid_id = 'agent_grid_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$agent_grid_update_request = new \FlowHunt\Model\AgentGridUpdateRequest(); // \FlowHunt\Model\AgentGridUpdateRequest

try {
    $result = $apiInstance->updateAgentGrid($agent_grid_id, $workspace_id, $agent_grid_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgentGridsApi->updateAgentGrid: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agent_grid_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **agent_grid_update_request** | [**\FlowHunt\Model\AgentGridUpdateRequest**](../Model/AgentGridUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AgentGridResponse**](../Model/AgentGridResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateAgentGridRow()`

```php
updateAgentGridRow($agent_grid_id, $row_id, $workspace_id, $agent_grid_row_update_request): array<string,mixed>
```

Update a row

Partial-update a row's cells (inline edit). Only fields present in the ``data`` body are written; the rest of the row stays untouched. Unique-key fields cannot be edited in place — delete and re-insert the row instead.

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


$apiInstance = new FlowHunt\Api\AgentGridsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$agent_grid_id = 'agent_grid_id_example'; // string
$row_id = 'row_id_example'; // string
$workspace_id = 'workspace_id_example'; // string
$agent_grid_row_update_request = new \FlowHunt\Model\AgentGridRowUpdateRequest(); // \FlowHunt\Model\AgentGridRowUpdateRequest

try {
    $result = $apiInstance->updateAgentGridRow($agent_grid_id, $row_id, $workspace_id, $agent_grid_row_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AgentGridsApi->updateAgentGridRow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agent_grid_id** | **string**|  | |
| **row_id** | **string**|  | |
| **workspace_id** | **string**|  | |
| **agent_grid_row_update_request** | [**\FlowHunt\Model\AgentGridRowUpdateRequest**](../Model/AgentGridRowUpdateRequest.md)|  | |

### Return type

**array<string,mixed>**

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
