# FlowHunt\WellKnownApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**aistudioProtectedResourceMetadata()**](WellKnownApi.md#aistudioProtectedResourceMetadata) | **GET** /.well-known/oauth-protected-resource/mcp/aistudio | Aistudio Protected Resource Metadata |
| [**amicitedProtectedResourceMetadata()**](WellKnownApi.md#amicitedProtectedResourceMetadata) | **GET** /.well-known/oauth-protected-resource/mcp/amicited/{workspace_id} | Amicited Protected Resource Metadata |
| [**amicitedSharedProtectedResourceMetadata()**](WellKnownApi.md#amicitedSharedProtectedResourceMetadata) | **GET** /.well-known/oauth-protected-resource/mcp/amicited | Amicited Shared Protected Resource Metadata |
| [**marketingProtectedResourceMetadata()**](WellKnownApi.md#marketingProtectedResourceMetadata) | **GET** /.well-known/oauth-protected-resource/mcp/marketing | Marketing Protected Resource Metadata |
| [**oauthAuthorizationServerMetadata()**](WellKnownApi.md#oauthAuthorizationServerMetadata) | **GET** /.well-known/oauth-authorization-server | Oauth Authorization Server Metadata |
| [**openaiAppsChallenge()**](WellKnownApi.md#openaiAppsChallenge) | **GET** /.well-known/openai-apps-challenge | Openai Apps Challenge |
| [**openidConfiguration()**](WellKnownApi.md#openidConfiguration) | **GET** /.well-known/openid-configuration | Openid Configuration |


## `aistudioProtectedResourceMetadata()`

```php
aistudioProtectedResourceMetadata(): array<string,mixed>
```

Aistudio Protected Resource Metadata

RFC 9728 metadata for the AI Studio MCP endpoint.  The resource names no workspace; the user picks one on the consent screen and the token carries it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\WellKnownApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->aistudioProtectedResourceMetadata();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WellKnownApi->aistudioProtectedResourceMetadata: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**array<string,mixed>**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `amicitedProtectedResourceMetadata()`

```php
amicitedProtectedResourceMetadata($workspace_id): array<string,mixed>
```

Amicited Protected Resource Metadata

RFC 9728 metadata for one workspace's AmICited MCP endpoint.  Built entirely from the path parameter with no repository call, so the response is identical for a real and an imaginary workspace and cannot be used to enumerate which ones exist.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\WellKnownApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->amicitedProtectedResourceMetadata($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WellKnownApi->amicitedProtectedResourceMetadata: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**|  | |

### Return type

**array<string,mixed>**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `amicitedSharedProtectedResourceMetadata()`

```php
amicitedSharedProtectedResourceMetadata(): array<string,mixed>
```

Amicited Shared Protected Resource Metadata

RFC 9728 metadata for the shared AmICited MCP endpoint.  The resource names no workspace; the user picks one on the consent screen and the token carries it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\WellKnownApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->amicitedSharedProtectedResourceMetadata();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WellKnownApi->amicitedSharedProtectedResourceMetadata: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**array<string,mixed>**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `marketingProtectedResourceMetadata()`

```php
marketingProtectedResourceMetadata(): array<string,mixed>
```

Marketing Protected Resource Metadata

RFC 9728 metadata for the canonical Marketing MCP endpoint.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\WellKnownApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->marketingProtectedResourceMetadata();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WellKnownApi->marketingProtectedResourceMetadata: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**array<string,mixed>**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `oauthAuthorizationServerMetadata()`

```php
oauthAuthorizationServerMetadata(): array<string,mixed>
```

Oauth Authorization Server Metadata

RFC 8414 metadata for FlowHunt's OAuth 2.1 authorization server.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\WellKnownApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->oauthAuthorizationServerMetadata();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WellKnownApi->oauthAuthorizationServerMetadata: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**array<string,mixed>**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `openaiAppsChallenge()`

```php
openaiAppsChallenge(): string
```

Openai Apps Challenge

Return the configured OpenAI domain-verification challenge token.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\WellKnownApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->openaiAppsChallenge();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WellKnownApi->openaiAppsChallenge: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `openidConfiguration()`

```php
openidConfiguration(): array<string,mixed>
```

Openid Configuration

The same document under its OpenID Connect Discovery name.  The MCP specification requires a server to publish at least one of the two locations but requires *clients* to support both, and real clients differ in which they try first. Serving one document from both paths costs a route and removes a class of \"works in Claude, not in ChatGPT\" failures.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FlowHunt\Api\WellKnownApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->openidConfiguration();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WellKnownApi->openidConfiguration: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**array<string,mixed>**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
