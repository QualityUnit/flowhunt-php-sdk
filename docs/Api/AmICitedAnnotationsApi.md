# FlowHunt\AmICitedAnnotationsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**bulkMutateAnnotations()**](AmICitedAnnotationsApi.md#bulkMutateAnnotations) | **POST** /v2/amicited/annotations/bulk | Bulk Mutate Annotations |
| [**closeAnnotation()**](AmICitedAnnotationsApi.md#closeAnnotation) | **POST** /v2/amicited/annotations/{annotation_id}/close | Close Annotation |
| [**createAnnotation()**](AmICitedAnnotationsApi.md#createAnnotation) | **POST** /v2/amicited/annotations | Create Annotation |
| [**deleteAnnotation()**](AmICitedAnnotationsApi.md#deleteAnnotation) | **DELETE** /v2/amicited/annotations/{annotation_id} | Delete Annotation |
| [**getAnnotation()**](AmICitedAnnotationsApi.md#getAnnotation) | **GET** /v2/amicited/annotations/{annotation_id} | Get Annotation |
| [**getAnnotationBehaviour()**](AmICitedAnnotationsApi.md#getAnnotationBehaviour) | **GET** /v2/amicited/annotations/{annotation_id}/behaviour | Get Annotation Behaviour |
| [**getAnnotationMetricRegistry()**](AmICitedAnnotationsApi.md#getAnnotationMetricRegistry) | **GET** /v2/amicited/annotations/metric-registry | Get Annotation Metric Registry |
| [**getAnnotationOverlay()**](AmICitedAnnotationsApi.md#getAnnotationOverlay) | **GET** /v2/amicited/annotations/overlay | Get Annotation Overlay |
| [**getAnnotationProgress()**](AmICitedAnnotationsApi.md#getAnnotationProgress) | **GET** /v2/amicited/annotations/{annotation_id}/progress | Get Annotation Progress |
| [**getAnnotationSparklines()**](AmICitedAnnotationsApi.md#getAnnotationSparklines) | **GET** /v2/amicited/annotations/sparklines | Get Annotation Sparklines |
| [**listAnnotations()**](AmICitedAnnotationsApi.md#listAnnotations) | **GET** /v2/amicited/annotations | List Annotations |
| [**reopenAnnotation()**](AmICitedAnnotationsApi.md#reopenAnnotation) | **POST** /v2/amicited/annotations/{annotation_id}/reopen | Reopen Annotation |
| [**resolveAnnotationCheckpoint()**](AmICitedAnnotationsApi.md#resolveAnnotationCheckpoint) | **POST** /v2/amicited/annotations/{annotation_id}/checkpoints/{checkpoint_id}/resolve | Resolve Annotation Checkpoint |
| [**updateAnnotation()**](AmICitedAnnotationsApi.md#updateAnnotation) | **PATCH** /v2/amicited/annotations/{annotation_id} | Update Annotation |


## `bulkMutateAnnotations()`

```php
bulkMutateAnnotations($workspace_id, $domain_id, $annotation_bulk_request): \FlowHunt\Model\AnnotationBulkResponse
```

Bulk Mutate Annotations

Apply one mutation to a bounded annotation selection.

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


$apiInstance = new FlowHunt\Api\AmICitedAnnotationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$annotation_bulk_request = new \FlowHunt\Model\AnnotationBulkRequest(); // \FlowHunt\Model\AnnotationBulkRequest

try {
    $result = $apiInstance->bulkMutateAnnotations($workspace_id, $domain_id, $annotation_bulk_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnnotationsApi->bulkMutateAnnotations: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **annotation_bulk_request** | [**\FlowHunt\Model\AnnotationBulkRequest**](../Model/AnnotationBulkRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AnnotationBulkResponse**](../Model/AnnotationBulkResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `closeAnnotation()`

```php
closeAnnotation($annotation_id, $workspace_id, $domain_id, $annotation_close_request): \FlowHunt\Model\AnnotationDetailResponse
```

Close Annotation

Close an annotation with a human Passed or Failed judgement.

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


$apiInstance = new FlowHunt\Api\AmICitedAnnotationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$annotation_id = 'annotation_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$annotation_close_request = new \FlowHunt\Model\AnnotationCloseRequest(); // \FlowHunt\Model\AnnotationCloseRequest

try {
    $result = $apiInstance->closeAnnotation($annotation_id, $workspace_id, $domain_id, $annotation_close_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnnotationsApi->closeAnnotation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **annotation_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **annotation_close_request** | [**\FlowHunt\Model\AnnotationCloseRequest**](../Model/AnnotationCloseRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AnnotationDetailResponse**](../Model/AnnotationDetailResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createAnnotation()`

```php
createAnnotation($workspace_id, $domain_id, $annotation_create_request): \FlowHunt\Model\AnnotationDetailResponse
```

Create Annotation

Create an annotation with optional nested expectations.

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


$apiInstance = new FlowHunt\Api\AmICitedAnnotationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$annotation_create_request = new \FlowHunt\Model\AnnotationCreateRequest(); // \FlowHunt\Model\AnnotationCreateRequest

try {
    $result = $apiInstance->createAnnotation($workspace_id, $domain_id, $annotation_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnnotationsApi->createAnnotation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **annotation_create_request** | [**\FlowHunt\Model\AnnotationCreateRequest**](../Model/AnnotationCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AnnotationDetailResponse**](../Model/AnnotationDetailResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteAnnotation()`

```php
deleteAnnotation($annotation_id, $workspace_id, $domain_id, $annotation_delete_request)
```

Delete Annotation

Soft-delete an annotation after explicit confirmation.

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


$apiInstance = new FlowHunt\Api\AmICitedAnnotationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$annotation_id = 'annotation_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$annotation_delete_request = new \FlowHunt\Model\AnnotationDeleteRequest(); // \FlowHunt\Model\AnnotationDeleteRequest

try {
    $apiInstance->deleteAnnotation($annotation_id, $workspace_id, $domain_id, $annotation_delete_request);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnnotationsApi->deleteAnnotation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **annotation_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **annotation_delete_request** | [**\FlowHunt\Model\AnnotationDeleteRequest**](../Model/AnnotationDeleteRequest.md)|  | |

### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAnnotation()`

```php
getAnnotation($annotation_id, $workspace_id, $domain_id): \FlowHunt\Model\AnnotationDetailResponse
```

Get Annotation

Return complete annotation detail and history.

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


$apiInstance = new FlowHunt\Api\AmICitedAnnotationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$annotation_id = 'annotation_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->getAnnotation($annotation_id, $workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnnotationsApi->getAnnotation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **annotation_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AnnotationDetailResponse**](../Model/AnnotationDetailResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAnnotationBehaviour()`

```php
getAnnotationBehaviour($annotation_id, $workspace_id, $domain_id): \FlowHunt\Model\AnnotationBehaviourResponse
```

Get Annotation Behaviour

Return Clarity visitor behaviour before and after the annotated change.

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


$apiInstance = new FlowHunt\Api\AmICitedAnnotationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$annotation_id = 'annotation_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->getAnnotationBehaviour($annotation_id, $workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnnotationsApi->getAnnotationBehaviour: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **annotation_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AnnotationBehaviourResponse**](../Model/AnnotationBehaviourResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAnnotationMetricRegistry()`

```php
getAnnotationMetricRegistry($scope_type, $workspace_id, $domain_id): \FlowHunt\Model\AnnotationMetricRegistryResponse
```

Get Annotation Metric Registry

Return metrics available for this domain and scope.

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


$apiInstance = new FlowHunt\Api\AmICitedAnnotationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$scope_type = new \FlowHunt\Model\\FlowHunt\Model\AnnotationScopeType(); // \FlowHunt\Model\AnnotationScopeType
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->getAnnotationMetricRegistry($scope_type, $workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnnotationsApi->getAnnotationMetricRegistry: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **scope_type** | [**\FlowHunt\Model\AnnotationScopeType**](../Model/.md)|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AnnotationMetricRegistryResponse**](../Model/AnnotationMetricRegistryResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAnnotationOverlay()`

```php
getAnnotationOverlay($workspace_id, $domain_id, $start, $end, $scope_type, $scope_value, $metric_keys): \FlowHunt\Model\AnnotationOverlayResponse
```

Get Annotation Overlay

Return thin annotations overlapping the requested chart range and scope.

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


$apiInstance = new FlowHunt\Api\AmICitedAnnotationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$start = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$end = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$scope_type = new \FlowHunt\Model\\FlowHunt\Model\AnnotationScopeType(); // \FlowHunt\Model\AnnotationScopeType
$scope_value = 'scope_value_example'; // string
$metric_keys = array('metric_keys_example'); // string[]

try {
    $result = $apiInstance->getAnnotationOverlay($workspace_id, $domain_id, $start, $end, $scope_type, $scope_value, $metric_keys);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnnotationsApi->getAnnotationOverlay: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **start** | **\DateTime**|  | |
| **end** | **\DateTime**|  | |
| **scope_type** | [**\FlowHunt\Model\AnnotationScopeType**](../Model/.md)|  | [optional] |
| **scope_value** | **string**|  | [optional] |
| **metric_keys** | [**string[]**](../Model/string.md)|  | [optional] |

### Return type

[**\FlowHunt\Model\AnnotationOverlayResponse**](../Model/AnnotationOverlayResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAnnotationProgress()`

```php
getAnnotationProgress($annotation_id, $workspace_id, $domain_id): \FlowHunt\Model\AnnotationProgressResponse
```

Get Annotation Progress

Return read-only in-flight checkpoint timelines.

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


$apiInstance = new FlowHunt\Api\AmICitedAnnotationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$annotation_id = 'annotation_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->getAnnotationProgress($annotation_id, $workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnnotationsApi->getAnnotationProgress: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **annotation_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AnnotationProgressResponse**](../Model/AnnotationProgressResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAnnotationSparklines()`

```php
getAnnotationSparklines($workspace_id, $domain_id, $annotation_id): \FlowHunt\Model\AnnotationSparklinesResponse
```

Get Annotation Sparklines

Measure a page capped at 25 annotations.  A full page costs 25 annotation progress measurements, ordinarily about one warehouse metric read per progress row. The existing optional history/context read can add another warehouse read per progress row.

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


$apiInstance = new FlowHunt\Api\AmICitedAnnotationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$annotation_id = array('annotation_id_example'); // string[]

try {
    $result = $apiInstance->getAnnotationSparklines($workspace_id, $domain_id, $annotation_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnnotationsApi->getAnnotationSparklines: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **annotation_id** | [**string[]**](../Model/string.md)|  | |

### Return type

[**\FlowHunt\Model\AnnotationSparklinesResponse**](../Model/AnnotationSparklinesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listAnnotations()`

```php
listAnnotations($workspace_id, $domain_id, $scope_type, $scope_value, $category, $created_by, $metric_key, $event_from, $event_to, $evaluate_from, $evaluate_to, $outcome, $status, $result, $needs_review, $search, $sort, $page, $page_size): \FlowHunt\Model\AnnotationListResponse
```

List Annotations

Return the filtered, paginated annotation management list.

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


$apiInstance = new FlowHunt\Api\AmICitedAnnotationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string
$domain_id = 'domain_id_example'; // string
$scope_type = new \FlowHunt\Model\\FlowHunt\Model\AnnotationScopeType(); // \FlowHunt\Model\AnnotationScopeType
$scope_value = 'scope_value_example'; // string
$category = new \FlowHunt\Model\\FlowHunt\Model\AnnotationCategory(); // \FlowHunt\Model\AnnotationCategory
$created_by = 'created_by_example'; // string
$metric_key = 'metric_key_example'; // string
$event_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$event_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$evaluate_from = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$evaluate_to = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$outcome = array(new \FlowHunt\Model\\FlowHunt\Model\AnnotationOutcome()); // \FlowHunt\Model\AnnotationOutcome[]
$status = new \FlowHunt\Model\\FlowHunt\Model\AnnotationStatus(); // \FlowHunt\Model\AnnotationStatus
$result = new \FlowHunt\Model\\FlowHunt\Model\AnnotationResult(); // \FlowHunt\Model\AnnotationResult
$needs_review = True; // bool
$search = 'search_example'; // string | Case-insensitive substring of the title or note.
$sort = new \FlowHunt\Model\\FlowHunt\Model\AnnotationSort(); // \FlowHunt\Model\AnnotationSort
$page = 1; // int
$page_size = 50; // int

try {
    $result = $apiInstance->listAnnotations($workspace_id, $domain_id, $scope_type, $scope_value, $category, $created_by, $metric_key, $event_from, $event_to, $evaluate_from, $evaluate_to, $outcome, $status, $result, $needs_review, $search, $sort, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnnotationsApi->listAnnotations: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |
| **domain_id** | **string**|  | |
| **scope_type** | [**\FlowHunt\Model\AnnotationScopeType**](../Model/.md)|  | [optional] |
| **scope_value** | **string**|  | [optional] |
| **category** | [**\FlowHunt\Model\AnnotationCategory**](../Model/.md)|  | [optional] |
| **created_by** | **string**|  | [optional] |
| **metric_key** | **string**|  | [optional] |
| **event_from** | **\DateTime**|  | [optional] |
| **event_to** | **\DateTime**|  | [optional] |
| **evaluate_from** | **\DateTime**|  | [optional] |
| **evaluate_to** | **\DateTime**|  | [optional] |
| **outcome** | [**\FlowHunt\Model\AnnotationOutcome[]**](../Model/\FlowHunt\Model\AnnotationOutcome.md)|  | [optional] |
| **status** | [**\FlowHunt\Model\AnnotationStatus**](../Model/.md)|  | [optional] |
| **result** | [**\FlowHunt\Model\AnnotationResult**](../Model/.md)|  | [optional] |
| **needs_review** | **bool**|  | [optional] |
| **search** | **string**| Case-insensitive substring of the title or note. | [optional] |
| **sort** | [**\FlowHunt\Model\AnnotationSort**](../Model/.md)|  | [optional] |
| **page** | **int**|  | [optional] [default to 1] |
| **page_size** | **int**|  | [optional] [default to 50] |

### Return type

[**\FlowHunt\Model\AnnotationListResponse**](../Model/AnnotationListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `reopenAnnotation()`

```php
reopenAnnotation($annotation_id, $workspace_id, $domain_id): \FlowHunt\Model\AnnotationDetailResponse
```

Reopen Annotation

Clear an annotation's human closing judgement.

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


$apiInstance = new FlowHunt\Api\AmICitedAnnotationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$annotation_id = 'annotation_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope

try {
    $result = $apiInstance->reopenAnnotation($annotation_id, $workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnnotationsApi->reopenAnnotation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **annotation_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |

### Return type

[**\FlowHunt\Model\AnnotationDetailResponse**](../Model/AnnotationDetailResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `resolveAnnotationCheckpoint()`

```php
resolveAnnotationCheckpoint($annotation_id, $checkpoint_id, $workspace_id, $domain_id, $annotation_resolve_request): \FlowHunt\Model\AnnotationDetailResponse
```

Resolve Annotation Checkpoint

Manually resolve a checkpoint while retaining its automatic result.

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


$apiInstance = new FlowHunt\Api\AmICitedAnnotationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$annotation_id = 'annotation_id_example'; // string
$checkpoint_id = 'checkpoint_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$annotation_resolve_request = new \FlowHunt\Model\AnnotationResolveRequest(); // \FlowHunt\Model\AnnotationResolveRequest

try {
    $result = $apiInstance->resolveAnnotationCheckpoint($annotation_id, $checkpoint_id, $workspace_id, $domain_id, $annotation_resolve_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnnotationsApi->resolveAnnotationCheckpoint: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **annotation_id** | **string**|  | |
| **checkpoint_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **annotation_resolve_request** | [**\FlowHunt\Model\AnnotationResolveRequest**](../Model/AnnotationResolveRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AnnotationDetailResponse**](../Model/AnnotationDetailResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateAnnotation()`

```php
updateAnnotation($annotation_id, $workspace_id, $domain_id, $annotation_update_request): \FlowHunt\Model\AnnotationDetailResponse
```

Update Annotation

Edit an annotation without changing its producer identity.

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


$apiInstance = new FlowHunt\Api\AmICitedAnnotationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$annotation_id = 'annotation_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Domain scope
$annotation_update_request = new \FlowHunt\Model\AnnotationUpdateRequest(); // \FlowHunt\Model\AnnotationUpdateRequest

try {
    $result = $apiInstance->updateAnnotation($annotation_id, $workspace_id, $domain_id, $annotation_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedAnnotationsApi->updateAnnotation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **annotation_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Domain scope | |
| **annotation_update_request** | [**\FlowHunt\Model\AnnotationUpdateRequest**](../Model/AnnotationUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\AnnotationDetailResponse**](../Model/AnnotationDetailResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
