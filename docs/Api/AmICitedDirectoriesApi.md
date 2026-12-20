# FlowHunt\AmICitedDirectoriesApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getDirectoryTree()**](AmICitedDirectoriesApi.md#getDirectoryTree) | **GET** /v2/amicited/directories | Get Directory Tree |


## `getDirectoryTree()`

```php
getDirectoryTree($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $directory, $depth, $sort_by, $sort_order, $offset, $limit): \FlowHunt\Model\AmICitedDirectoryTreeResponse
```

Get Directory Tree

Return one level of the site's directory tree, across every search engine.  One level per call rather than the whole tree: a client asks for the root, then for the children of whatever the user opened, and each row's ``has_children`` says whether opening it will return anything. A subtree read is a range scan over that subtree's clustered directory prefix, so expanding a deep node costs what that node holds rather than what the site does.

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


$apiInstance = new FlowHunt\Api\AmICitedDirectoriesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the window
$end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the window, inclusive
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$filter = array('filter_example'); // string[]
$comparison_start_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | First day of the comparison window
$comparison_end_date = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime | Last day of the comparison window, inclusive
$directory = '/'; // string
$depth = 56; // int
$sort_by = new \FlowHunt\Model\\FlowHunt\Model\DirectoryTreeSort(); // \FlowHunt\Model\DirectoryTreeSort
$sort_order = new \FlowHunt\Model\\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder(); // \FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder
$offset = 0; // int
$limit = 50; // int

try {
    $result = $apiInstance->getDirectoryTree($start_date, $end_date, $workspace_id, $domain_id, $filter, $comparison_start_date, $comparison_end_date, $directory, $depth, $sort_by, $sort_order, $offset, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedDirectoriesApi->getDirectoryTree: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **start_date** | **\DateTime**| First day of the window | |
| **end_date** | **\DateTime**| Last day of the window, inclusive | |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **filter** | [**string[]**](../Model/string.md)|  | [optional] |
| **comparison_start_date** | **\DateTime**| First day of the comparison window | [optional] |
| **comparison_end_date** | **\DateTime**| Last day of the comparison window, inclusive | [optional] |
| **directory** | **string**|  | [optional] [default to &#39;/&#39;] |
| **depth** | **int**|  | [optional] |
| **sort_by** | [**\FlowHunt\Model\DirectoryTreeSort**](../Model/.md)|  | [optional] |
| **sort_order** | [**\FlowHunt\Model\AppDomainAmicitedKeywordWarehouseModelsSortOrder**](../Model/.md)|  | [optional] |
| **offset** | **int**|  | [optional] [default to 0] |
| **limit** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AmICitedDirectoryTreeResponse**](../Model/AmICitedDirectoryTreeResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
