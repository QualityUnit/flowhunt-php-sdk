# FlowHunt\AmICitedChatGPTAdsApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**archiveChatgptAdsCustomAudience()**](AmICitedChatGPTAdsApi.md#archiveChatgptAdsCustomAudience) | **POST** /v2/amicited/chatgpt-platform/audiences/{audience_id}/archive | Archive Chatgpt Ads Custom Audience |
| [**changeChatgptAdsCustomAudienceMembers()**](AmICitedChatGPTAdsApi.md#changeChatgptAdsCustomAudienceMembers) | **POST** /v2/amicited/chatgpt-platform/audiences/{audience_id}/members | Change Chatgpt Ads Custom Audience Members |
| [**createChatgptAd()**](AmICitedChatGPTAdsApi.md#createChatgptAd) | **POST** /v2/amicited/chatgpt-platform/creatives | Create Chatgpt Ad |
| [**createChatgptAdGroup()**](AmICitedChatGPTAdsApi.md#createChatgptAdGroup) | **POST** /v2/amicited/chatgpt-platform/ad-groups | Create Chatgpt Ad Group |
| [**createChatgptAdsCampaign()**](AmICitedChatGPTAdsApi.md#createChatgptAdsCampaign) | **POST** /v2/amicited/chatgpt-platform/campaigns | Create Chatgpt Ads Campaign |
| [**createChatgptAdsConversionsApiKey()**](AmICitedChatGPTAdsApi.md#createChatgptAdsConversionsApiKey) | **POST** /v2/amicited/chatgpt-platform/conversions/api-keys | Create Chatgpt Ads Conversions Api Key |
| [**createChatgptAdsCustomAudience()**](AmICitedChatGPTAdsApi.md#createChatgptAdsCustomAudience) | **POST** /v2/amicited/chatgpt-platform/audiences | Create Chatgpt Ads Custom Audience |
| [**createChatgptAdsEventSetting()**](AmICitedChatGPTAdsApi.md#createChatgptAdsEventSetting) | **POST** /v2/amicited/chatgpt-platform/conversions/event-settings | Create Chatgpt Ads Event Setting |
| [**createChatgptAdsPixel()**](AmICitedChatGPTAdsApi.md#createChatgptAdsPixel) | **POST** /v2/amicited/chatgpt-platform/conversions/pixels | Create Chatgpt Ads Pixel |
| [**getAdsSemanticMap()**](AmICitedChatGPTAdsApi.md#getAdsSemanticMap) | **GET** /v2/amicited/chatgpt-platform/semantic-map | Get Ads Semantic Map |
| [**getAdsSemanticMapStatus()**](AmICitedChatGPTAdsApi.md#getAdsSemanticMapStatus) | **GET** /v2/amicited/chatgpt-platform/semantic-map/status | Get Ads Semantic Map Status |
| [**getChatgptAdsBulkJob()**](AmICitedChatGPTAdsApi.md#getChatgptAdsBulkJob) | **GET** /v2/amicited/chatgpt-platform/bulk-jobs/{job_id} | Get Chatgpt Ads Bulk Job |
| [**getChatgptAdsConnection()**](AmICitedChatGPTAdsApi.md#getChatgptAdsConnection) | **GET** /v2/amicited/chatgpt-platform/connection | Get Chatgpt Ads Connection |
| [**getChatgptAdsCustomAudience()**](AmICitedChatGPTAdsApi.md#getChatgptAdsCustomAudience) | **GET** /v2/amicited/chatgpt-platform/audiences/{audience_id} | Get Chatgpt Ads Custom Audience |
| [**getChatgptAdsCustomAudienceOperation()**](AmICitedChatGPTAdsApi.md#getChatgptAdsCustomAudienceOperation) | **GET** /v2/amicited/chatgpt-platform/audiences/{audience_id}/operations/{operation_id} | Get Chatgpt Ads Custom Audience Operation |
| [**getChatgptAdsEntity()**](AmICitedChatGPTAdsApi.md#getChatgptAdsEntity) | **GET** /v2/amicited/chatgpt-platform/{resource}/{resource_id} | Get Chatgpt Ads Entity |
| [**listChatgptAdGroups()**](AmICitedChatGPTAdsApi.md#listChatgptAdGroups) | **GET** /v2/amicited/chatgpt-platform/ad-groups | List Chatgpt Ad Groups |
| [**listChatgptAds()**](AmICitedChatGPTAdsApi.md#listChatgptAds) | **GET** /v2/amicited/chatgpt-platform/creatives | List Chatgpt Ads |
| [**listChatgptAdsBulkJobOperations()**](AmICitedChatGPTAdsApi.md#listChatgptAdsBulkJobOperations) | **GET** /v2/amicited/chatgpt-platform/bulk-jobs/{job_id}/operations | List Chatgpt Ads Bulk Job Operations |
| [**listChatgptAdsCampaigns()**](AmICitedChatGPTAdsApi.md#listChatgptAdsCampaigns) | **GET** /v2/amicited/chatgpt-platform/campaigns | List Chatgpt Ads Campaigns |
| [**listChatgptAdsCustomAudiences()**](AmICitedChatGPTAdsApi.md#listChatgptAdsCustomAudiences) | **GET** /v2/amicited/chatgpt-platform/audiences | List Chatgpt Ads Custom Audiences |
| [**listChatgptAdsEventSettings()**](AmICitedChatGPTAdsApi.md#listChatgptAdsEventSettings) | **GET** /v2/amicited/chatgpt-platform/conversions/event-settings | List Chatgpt Ads Event Settings |
| [**listChatgptAdsRecentPixelEvents()**](AmICitedChatGPTAdsApi.md#listChatgptAdsRecentPixelEvents) | **GET** /v2/amicited/chatgpt-platform/conversions/events | List Chatgpt Ads Recent Pixel Events |
| [**mergeChatgptAdsCustomAudiences()**](AmICitedChatGPTAdsApi.md#mergeChatgptAdsCustomAudiences) | **POST** /v2/amicited/chatgpt-platform/audiences/merge | Merge Chatgpt Ads Custom Audiences |
| [**previewChatgptAd()**](AmICitedChatGPTAdsApi.md#previewChatgptAd) | **POST** /v2/amicited/chatgpt-platform/ads/{ad_id}/preview | Preview Chatgpt Ad |
| [**queryChatgptAdsConversionInsights()**](AmICitedChatGPTAdsApi.md#queryChatgptAdsConversionInsights) | **POST** /v2/amicited/chatgpt-platform/insights/conversions | Query Chatgpt Ads Conversion Insights |
| [**queryChatgptAdsInsights()**](AmICitedChatGPTAdsApi.md#queryChatgptAdsInsights) | **POST** /v2/amicited/chatgpt-platform/insights | Query Chatgpt Ads Insights |
| [**regenerateAdsSemanticMap()**](AmICitedChatGPTAdsApi.md#regenerateAdsSemanticMap) | **POST** /v2/amicited/chatgpt-platform/semantic-map/regenerate | Regenerate Ads Semantic Map |
| [**replaceChatgptAdsCustomAudienceMembers()**](AmICitedChatGPTAdsApi.md#replaceChatgptAdsCustomAudienceMembers) | **POST** /v2/amicited/chatgpt-platform/audiences/{audience_id}/replace | Replace Chatgpt Ads Custom Audience Members |
| [**searchChatgptAdsLocations()**](AmICitedChatGPTAdsApi.md#searchChatgptAdsLocations) | **GET** /v2/amicited/chatgpt-platform/locations | Search Chatgpt Ads Locations |
| [**sendChatgptAdsConversionEvents()**](AmICitedChatGPTAdsApi.md#sendChatgptAdsConversionEvents) | **POST** /v2/amicited/chatgpt-platform/conversions/events | Send Chatgpt Ads Conversion Events |
| [**setChatgptAdsEntityStatus()**](AmICitedChatGPTAdsApi.md#setChatgptAdsEntityStatus) | **POST** /v2/amicited/chatgpt-platform/{resource}/{resource_id}/status | Set Chatgpt Ads Entity Status |
| [**submitChatgptAdsBulkJob()**](AmICitedChatGPTAdsApi.md#submitChatgptAdsBulkJob) | **POST** /v2/amicited/chatgpt-platform/bulk-jobs | Submit Chatgpt Ads Bulk Job |
| [**suggestChatgptAdGroupHints()**](AmICitedChatGPTAdsApi.md#suggestChatgptAdGroupHints) | **GET** /v2/amicited/chatgpt-platform/ad-groups/{ad_group_id}/hint-suggestions | Suggest Chatgpt Ad Group Hints |
| [**updateChatgptAd()**](AmICitedChatGPTAdsApi.md#updateChatgptAd) | **POST** /v2/amicited/chatgpt-platform/creatives/{ad_id} | Update Chatgpt Ad |
| [**updateChatgptAdGroup()**](AmICitedChatGPTAdsApi.md#updateChatgptAdGroup) | **POST** /v2/amicited/chatgpt-platform/ad-groups/{ad_group_id} | Update Chatgpt Ad Group |
| [**updateChatgptAdGroupContextHints()**](AmICitedChatGPTAdsApi.md#updateChatgptAdGroupContextHints) | **POST** /v2/amicited/chatgpt-platform/ad-groups/{ad_group_id}/context-hints | Update Chatgpt Ad Group Context Hints |
| [**updateChatgptAdsCampaign()**](AmICitedChatGPTAdsApi.md#updateChatgptAdsCampaign) | **POST** /v2/amicited/chatgpt-platform/campaigns/{campaign_id} | Update Chatgpt Ads Campaign |
| [**updateChatgptAdsFeedProducts()**](AmICitedChatGPTAdsApi.md#updateChatgptAdsFeedProducts) | **PATCH** /v2/amicited/chatgpt-platform/feeds/{feed_id}/products | Update Chatgpt Ads Feed Products |
| [**uploadChatgptAdsCreative()**](AmICitedChatGPTAdsApi.md#uploadChatgptAdsCreative) | **POST** /v2/amicited/chatgpt-platform/uploads | Upload Chatgpt Ads Creative |
| [**uploadChatgptAdsCustomAudienceFile()**](AmICitedChatGPTAdsApi.md#uploadChatgptAdsCustomAudienceFile) | **POST** /v2/amicited/chatgpt-platform/audiences/upload | Upload Chatgpt Ads Custom Audience File |


## `archiveChatgptAdsCustomAudience()`

```php
archiveChatgptAdsCustomAudience($audience_id, $workspace_id): \FlowHunt\Model\ChatGPTAdsCustomAudienceResponse
```

Archive Chatgpt Ads Custom Audience

Archive a custom audience.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$audience_id = 'audience_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->archiveChatgptAdsCustomAudience($audience_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->archiveChatgptAdsCustomAudience: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **audience_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\ChatGPTAdsCustomAudienceResponse**](../Model/ChatGPTAdsCustomAudienceResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `changeChatgptAdsCustomAudienceMembers()`

```php
changeChatgptAdsCustomAudienceMembers($audience_id, $workspace_id, $chat_gpt_ads_custom_audience_members_request): \FlowHunt\Model\ChatGPTAdsCustomAudienceOperationResponse
```

Change Chatgpt Ads Custom Audience Members

Add or remove file-backed or inline audience members.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$audience_id = 'audience_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_custom_audience_members_request = new \FlowHunt\Model\ChatGPTAdsCustomAudienceMembersRequest(); // \FlowHunt\Model\ChatGPTAdsCustomAudienceMembersRequest

try {
    $result = $apiInstance->changeChatgptAdsCustomAudienceMembers($audience_id, $workspace_id, $chat_gpt_ads_custom_audience_members_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->changeChatgptAdsCustomAudienceMembers: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **audience_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_custom_audience_members_request** | [**\FlowHunt\Model\ChatGPTAdsCustomAudienceMembersRequest**](../Model/ChatGPTAdsCustomAudienceMembersRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ChatGPTAdsCustomAudienceOperationResponse**](../Model/ChatGPTAdsCustomAudienceOperationResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createChatgptAd()`

```php
createChatgptAd($workspace_id, $chat_gpt_ads_ad_create_request): array<string,mixed>
```

Create Chatgpt Ad

Create an ad. The image is uploaded server-side, then the ad enters review.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_ad_create_request = new \FlowHunt\Model\ChatGPTAdsAdCreateRequest(); // \FlowHunt\Model\ChatGPTAdsAdCreateRequest

try {
    $result = $apiInstance->createChatgptAd($workspace_id, $chat_gpt_ads_ad_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->createChatgptAd: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_ad_create_request** | [**\FlowHunt\Model\ChatGPTAdsAdCreateRequest**](../Model/ChatGPTAdsAdCreateRequest.md)|  | |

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

## `createChatgptAdGroup()`

```php
createChatgptAdGroup($workspace_id, $chat_gpt_ads_ad_group_create_request): array<string,mixed>
```

Create Chatgpt Ad Group

Create an ad group in a campaign, with its bid and optional hints.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_ad_group_create_request = new \FlowHunt\Model\ChatGPTAdsAdGroupCreateRequest(); // \FlowHunt\Model\ChatGPTAdsAdGroupCreateRequest

try {
    $result = $apiInstance->createChatgptAdGroup($workspace_id, $chat_gpt_ads_ad_group_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->createChatgptAdGroup: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_ad_group_create_request** | [**\FlowHunt\Model\ChatGPTAdsAdGroupCreateRequest**](../Model/ChatGPTAdsAdGroupCreateRequest.md)|  | |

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

## `createChatgptAdsCampaign()`

```php
createChatgptAdsCampaign($workspace_id, $chat_gpt_ads_campaign_create_request): array<string,mixed>
```

Create Chatgpt Ads Campaign

Create a campaign. It is created paused and spends nothing until started.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_campaign_create_request = new \FlowHunt\Model\ChatGPTAdsCampaignCreateRequest(); // \FlowHunt\Model\ChatGPTAdsCampaignCreateRequest

try {
    $result = $apiInstance->createChatgptAdsCampaign($workspace_id, $chat_gpt_ads_campaign_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->createChatgptAdsCampaign: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_campaign_create_request** | [**\FlowHunt\Model\ChatGPTAdsCampaignCreateRequest**](../Model/ChatGPTAdsCampaignCreateRequest.md)|  | |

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

## `createChatgptAdsConversionsApiKey()`

```php
createChatgptAdsConversionsApiKey($workspace_id, $chat_gpt_ads_api_key_create_request): array<string,mixed>
```

Create Chatgpt Ads Conversions Api Key

Mint a Conversions API key. The secret is returned once and never again.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_api_key_create_request = new \FlowHunt\Model\ChatGPTAdsApiKeyCreateRequest(); // \FlowHunt\Model\ChatGPTAdsApiKeyCreateRequest

try {
    $result = $apiInstance->createChatgptAdsConversionsApiKey($workspace_id, $chat_gpt_ads_api_key_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->createChatgptAdsConversionsApiKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_api_key_create_request** | [**\FlowHunt\Model\ChatGPTAdsApiKeyCreateRequest**](../Model/ChatGPTAdsApiKeyCreateRequest.md)|  | |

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

## `createChatgptAdsCustomAudience()`

```php
createChatgptAdsCustomAudience($workspace_id, $chat_gpt_ads_custom_audience_create_request): \FlowHunt\Model\ChatGPTAdsCustomAudienceResponse
```

Create Chatgpt Ads Custom Audience

Create an empty or uploaded-file-backed custom audience.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_custom_audience_create_request = new \FlowHunt\Model\ChatGPTAdsCustomAudienceCreateRequest(); // \FlowHunt\Model\ChatGPTAdsCustomAudienceCreateRequest

try {
    $result = $apiInstance->createChatgptAdsCustomAudience($workspace_id, $chat_gpt_ads_custom_audience_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->createChatgptAdsCustomAudience: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_custom_audience_create_request** | [**\FlowHunt\Model\ChatGPTAdsCustomAudienceCreateRequest**](../Model/ChatGPTAdsCustomAudienceCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ChatGPTAdsCustomAudienceResponse**](../Model/ChatGPTAdsCustomAudienceResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createChatgptAdsEventSetting()`

```php
createChatgptAdsEventSetting($workspace_id, $chat_gpt_ads_event_setting_create_request): array<string,mixed>
```

Create Chatgpt Ads Event Setting

Define a conversion event, which conversion bidding requires.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_event_setting_create_request = new \FlowHunt\Model\ChatGPTAdsEventSettingCreateRequest(); // \FlowHunt\Model\ChatGPTAdsEventSettingCreateRequest

try {
    $result = $apiInstance->createChatgptAdsEventSetting($workspace_id, $chat_gpt_ads_event_setting_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->createChatgptAdsEventSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_event_setting_create_request** | [**\FlowHunt\Model\ChatGPTAdsEventSettingCreateRequest**](../Model/ChatGPTAdsEventSettingCreateRequest.md)|  | |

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

## `createChatgptAdsPixel()`

```php
createChatgptAdsPixel($workspace_id, $chat_gpt_ads_pixel_create_request): array<string,mixed>
```

Create Chatgpt Ads Pixel

Create a web pixel.  The response carries the only copy of its ids: the API has no endpoint to read a pixel back, so the caller must show them.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_pixel_create_request = new \FlowHunt\Model\ChatGPTAdsPixelCreateRequest(); // \FlowHunt\Model\ChatGPTAdsPixelCreateRequest

try {
    $result = $apiInstance->createChatgptAdsPixel($workspace_id, $chat_gpt_ads_pixel_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->createChatgptAdsPixel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_pixel_create_request** | [**\FlowHunt\Model\ChatGPTAdsPixelCreateRequest**](../Model/ChatGPTAdsPixelCreateRequest.md)|  | |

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

## `getAdsSemanticMap()`

```php
getAdsSemanticMap($workspace_id, $domain_id): \FlowHunt\Model\AdsSemanticMapResponse
```

Get Ads Semantic Map

Return the ad account's semantic map: hints, targeted pages, fan-out queries.  One document for the whole account. Each point carries its campaign and ad group, so the dashboard, a campaign and an ad group all render from this single projection — narrowing the view filters points rather than moving them.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain whose prompts to plot

try {
    $result = $apiInstance->getAdsSemanticMap($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->getAdsSemanticMap: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain whose prompts to plot | |

### Return type

[**\FlowHunt\Model\AdsSemanticMapResponse**](../Model/AdsSemanticMapResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAdsSemanticMapStatus()`

```php
getAdsSemanticMapStatus($workspace_id, $domain_id): \FlowHunt\Model\SemanticMapStatusResponse
```

Get Ads Semantic Map Status

Return only the map's generation status (a cheap poll while it builds).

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain whose prompts to plot

try {
    $result = $apiInstance->getAdsSemanticMapStatus($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->getAdsSemanticMapStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain whose prompts to plot | |

### Return type

[**\FlowHunt\Model\SemanticMapStatusResponse**](../Model/SemanticMapStatusResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getChatgptAdsBulkJob()`

```php
getChatgptAdsBulkJob($job_id, $workspace_id): array<string,mixed>
```

Get Chatgpt Ads Bulk Job

Read a bulk job's status, for polling it to a terminal state.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$job_id = 'job_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getChatgptAdsBulkJob($job_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->getChatgptAdsBulkJob: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **job_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

**array<string,mixed>**

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getChatgptAdsConnection()`

```php
getChatgptAdsConnection($workspace_id): \FlowHunt\Model\ChatGPTAdsConnectionResponse
```

Get Chatgpt Ads Connection

Report whether ChatGPT Ads is connected, and which ad account.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getChatgptAdsConnection($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->getChatgptAdsConnection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\ChatGPTAdsConnectionResponse**](../Model/ChatGPTAdsConnectionResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getChatgptAdsCustomAudience()`

```php
getChatgptAdsCustomAudience($audience_id, $workspace_id): \FlowHunt\Model\ChatGPTAdsCustomAudienceResponse
```

Get Chatgpt Ads Custom Audience

Read one custom audience.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$audience_id = 'audience_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getChatgptAdsCustomAudience($audience_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->getChatgptAdsCustomAudience: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **audience_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\ChatGPTAdsCustomAudienceResponse**](../Model/ChatGPTAdsCustomAudienceResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getChatgptAdsCustomAudienceOperation()`

```php
getChatgptAdsCustomAudienceOperation($audience_id, $operation_id, $workspace_id): \FlowHunt\Model\ChatGPTAdsCustomAudienceOperationResponse
```

Get Chatgpt Ads Custom Audience Operation

Poll an audience membership operation.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$audience_id = 'audience_id_example'; // string
$operation_id = 'operation_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getChatgptAdsCustomAudienceOperation($audience_id, $operation_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->getChatgptAdsCustomAudienceOperation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **audience_id** | **string**|  | |
| **operation_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\ChatGPTAdsCustomAudienceOperationResponse**](../Model/ChatGPTAdsCustomAudienceOperationResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getChatgptAdsEntity()`

```php
getChatgptAdsEntity($resource, $resource_id, $workspace_id): array<string,mixed>
```

Get Chatgpt Ads Entity

Read one campaign, ad group, or ad for its detail view.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$resource = 'resource_example'; // string
$resource_id = 'resource_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getChatgptAdsEntity($resource, $resource_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->getChatgptAdsEntity: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **resource** | **string**|  | |
| **resource_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

**array<string,mixed>**

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listChatgptAdGroups()`

```php
listChatgptAdGroups($campaign_id, $workspace_id, $limit, $after, $before): \FlowHunt\Model\ChatGPTAdsEntitiesResponse
```

List Chatgpt Ad Groups

List a campaign's ad groups. The API requires the parent campaign id.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$campaign_id = 'campaign_id_example'; // string | Campaign whose ad groups to list
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$limit = 56; // int | Rows per page
$after = 'after_example'; // string | Cursor from a previous last_id
$before = 'before_example'; // string | Cursor from a previous first_id

try {
    $result = $apiInstance->listChatgptAdGroups($campaign_id, $workspace_id, $limit, $after, $before);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->listChatgptAdGroups: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **campaign_id** | **string**| Campaign whose ad groups to list | |
| **workspace_id** | **string**| Workspace scope | |
| **limit** | **int**| Rows per page | [optional] |
| **after** | **string**| Cursor from a previous last_id | [optional] |
| **before** | **string**| Cursor from a previous first_id | [optional] |

### Return type

[**\FlowHunt\Model\ChatGPTAdsEntitiesResponse**](../Model/ChatGPTAdsEntitiesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listChatgptAds()`

```php
listChatgptAds($ad_group_id, $workspace_id, $limit, $after, $before): \FlowHunt\Model\ChatGPTAdsEntitiesResponse
```

List Chatgpt Ads

List an ad group's ads. The API requires the parent ad group id.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$ad_group_id = 'ad_group_id_example'; // string | Ad group whose ads to list
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$limit = 56; // int | Rows per page
$after = 'after_example'; // string | Cursor from a previous last_id
$before = 'before_example'; // string | Cursor from a previous first_id

try {
    $result = $apiInstance->listChatgptAds($ad_group_id, $workspace_id, $limit, $after, $before);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->listChatgptAds: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ad_group_id** | **string**| Ad group whose ads to list | |
| **workspace_id** | **string**| Workspace scope | |
| **limit** | **int**| Rows per page | [optional] |
| **after** | **string**| Cursor from a previous last_id | [optional] |
| **before** | **string**| Cursor from a previous first_id | [optional] |

### Return type

[**\FlowHunt\Model\ChatGPTAdsEntitiesResponse**](../Model/ChatGPTAdsEntitiesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listChatgptAdsBulkJobOperations()`

```php
listChatgptAdsBulkJobOperations($job_id, $workspace_id, $limit, $after, $before): array<string,mixed>
```

List Chatgpt Ads Bulk Job Operations

Per-operation results: what each one did, or why it did not.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$job_id = 'job_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$limit = 56; // int | Rows per page
$after = 'after_example'; // string | Cursor from a previous last_id
$before = 'before_example'; // string | Cursor from a previous first_id

try {
    $result = $apiInstance->listChatgptAdsBulkJobOperations($job_id, $workspace_id, $limit, $after, $before);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->listChatgptAdsBulkJobOperations: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **job_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **limit** | **int**| Rows per page | [optional] |
| **after** | **string**| Cursor from a previous last_id | [optional] |
| **before** | **string**| Cursor from a previous first_id | [optional] |

### Return type

**array<string,mixed>**

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listChatgptAdsCampaigns()`

```php
listChatgptAdsCampaigns($workspace_id, $limit, $after, $before): \FlowHunt\Model\ChatGPTAdsCampaignsResponse
```

List Chatgpt Ads Campaigns

List campaigns, for the insights scope selector.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$limit = 56; // int | Rows per page
$after = 'after_example'; // string | Cursor from a previous last_id
$before = 'before_example'; // string | Cursor from a previous first_id

try {
    $result = $apiInstance->listChatgptAdsCampaigns($workspace_id, $limit, $after, $before);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->listChatgptAdsCampaigns: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **limit** | **int**| Rows per page | [optional] |
| **after** | **string**| Cursor from a previous last_id | [optional] |
| **before** | **string**| Cursor from a previous first_id | [optional] |

### Return type

[**\FlowHunt\Model\ChatGPTAdsCampaignsResponse**](../Model/ChatGPTAdsCampaignsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listChatgptAdsCustomAudiences()`

```php
listChatgptAdsCustomAudiences($workspace_id, $limit, $after, $before, $intended_use, $custom_audience_ids, $matched_count_granularity): \FlowHunt\Model\ChatGPTAdsCustomAudiencesResponse
```

List Chatgpt Ads Custom Audiences

List custom audiences, preserving repeated audience-id query parameters.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$limit = 56; // int
$after = 'after_example'; // string
$before = 'before_example'; // string
$intended_use = 'intended_use_example'; // string
$custom_audience_ids = array('custom_audience_ids_example'); // string[]
$matched_count_granularity = 'matched_count_granularity_example'; // string

try {
    $result = $apiInstance->listChatgptAdsCustomAudiences($workspace_id, $limit, $after, $before, $intended_use, $custom_audience_ids, $matched_count_granularity);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->listChatgptAdsCustomAudiences: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **limit** | **int**|  | [optional] |
| **after** | **string**|  | [optional] |
| **before** | **string**|  | [optional] |
| **intended_use** | **string**|  | [optional] |
| **custom_audience_ids** | [**string[]**](../Model/string.md)|  | [optional] |
| **matched_count_granularity** | **string**|  | [optional] |

### Return type

[**\FlowHunt\Model\ChatGPTAdsCustomAudiencesResponse**](../Model/ChatGPTAdsCustomAudiencesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listChatgptAdsEventSettings()`

```php
listChatgptAdsEventSettings($workspace_id, $limit, $after, $before): array<string,mixed>
```

List Chatgpt Ads Event Settings

List conversion event definitions, their sources and what references them.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$limit = 56; // int | Rows per page
$after = 'after_example'; // string | Cursor from a previous last_id
$before = 'before_example'; // string | Cursor from a previous first_id

try {
    $result = $apiInstance->listChatgptAdsEventSettings($workspace_id, $limit, $after, $before);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->listChatgptAdsEventSettings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **limit** | **int**| Rows per page | [optional] |
| **after** | **string**| Cursor from a previous last_id | [optional] |
| **before** | **string**| Cursor from a previous first_id | [optional] |

### Return type

**array<string,mixed>**

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listChatgptAdsRecentPixelEvents()`

```php
listChatgptAdsRecentPixelEvents($pixel_id, $workspace_id): array<string,mixed>
```

List Chatgpt Ads Recent Pixel Events

Read recent events received for a pixel.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$pixel_id = 'pixel_id_example'; // string | Pixel whose recent events to inspect
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->listChatgptAdsRecentPixelEvents($pixel_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->listChatgptAdsRecentPixelEvents: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pixel_id** | **string**| Pixel whose recent events to inspect | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

**array<string,mixed>**

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `mergeChatgptAdsCustomAudiences()`

```php
mergeChatgptAdsCustomAudiences($workspace_id, $chat_gpt_ads_custom_audience_merge_request): \FlowHunt\Model\ChatGPTAdsCustomAudienceResponse
```

Merge Chatgpt Ads Custom Audiences

Merge ready audiences into a new custom audience.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_custom_audience_merge_request = new \FlowHunt\Model\ChatGPTAdsCustomAudienceMergeRequest(); // \FlowHunt\Model\ChatGPTAdsCustomAudienceMergeRequest

try {
    $result = $apiInstance->mergeChatgptAdsCustomAudiences($workspace_id, $chat_gpt_ads_custom_audience_merge_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->mergeChatgptAdsCustomAudiences: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_custom_audience_merge_request** | [**\FlowHunt\Model\ChatGPTAdsCustomAudienceMergeRequest**](../Model/ChatGPTAdsCustomAudienceMergeRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ChatGPTAdsCustomAudienceResponse**](../Model/ChatGPTAdsCustomAudienceResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `previewChatgptAd()`

```php
previewChatgptAd($ad_id, $workspace_id): \FlowHunt\Model\ChatGPTAdsAdPreviewResponse
```

Preview Chatgpt Ad

Create a 24-hour preview link without changing ad delivery.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$ad_id = 'ad_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->previewChatgptAd($ad_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->previewChatgptAd: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ad_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\ChatGPTAdsAdPreviewResponse**](../Model/ChatGPTAdsAdPreviewResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `queryChatgptAdsConversionInsights()`

```php
queryChatgptAdsConversionInsights($workspace_id, $chat_gpt_ads_conversion_insights_request): \FlowHunt\Model\ChatGPTAdsConversionInsightsResponse
```

Query Chatgpt Ads Conversion Insights

Read conversion-attribution insights.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_conversion_insights_request = new \FlowHunt\Model\ChatGPTAdsConversionInsightsRequest(); // \FlowHunt\Model\ChatGPTAdsConversionInsightsRequest

try {
    $result = $apiInstance->queryChatgptAdsConversionInsights($workspace_id, $chat_gpt_ads_conversion_insights_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->queryChatgptAdsConversionInsights: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_conversion_insights_request** | [**\FlowHunt\Model\ChatGPTAdsConversionInsightsRequest**](../Model/ChatGPTAdsConversionInsightsRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ChatGPTAdsConversionInsightsResponse**](../Model/ChatGPTAdsConversionInsightsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `queryChatgptAdsInsights()`

```php
queryChatgptAdsInsights($workspace_id, $chat_gpt_ads_insights_request): \FlowHunt\Model\ChatGPTAdsInsightsResponse
```

Query Chatgpt Ads Insights

Run an insights query.  POST rather than GET: the query carries repeated structured objects (time_ranges, filters, sort) that are unwieldy and easy to mis-encode as query strings.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_insights_request = new \FlowHunt\Model\ChatGPTAdsInsightsRequest(); // \FlowHunt\Model\ChatGPTAdsInsightsRequest

try {
    $result = $apiInstance->queryChatgptAdsInsights($workspace_id, $chat_gpt_ads_insights_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->queryChatgptAdsInsights: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_insights_request** | [**\FlowHunt\Model\ChatGPTAdsInsightsRequest**](../Model/ChatGPTAdsInsightsRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ChatGPTAdsInsightsResponse**](../Model/ChatGPTAdsInsightsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `regenerateAdsSemanticMap()`

```php
regenerateAdsSemanticMap($workspace_id, $domain_id, $ad_group_id): \FlowHunt\Model\SemanticMapRegenerateResponse
```

Regenerate Ads Semantic Map

Queue a rebuild of the ad account's semantic map (Celery, singleton).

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | AmICited domain whose prompts to plot
$ad_group_id = 'ad_group_id_example'; // string | Also vectorize this ad group's landing pages. Only its own screen plots page content, and a page costs ~300 embeddings, so this is opt-in.

try {
    $result = $apiInstance->regenerateAdsSemanticMap($workspace_id, $domain_id, $ad_group_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->regenerateAdsSemanticMap: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| AmICited domain whose prompts to plot | |
| **ad_group_id** | **string**| Also vectorize this ad group&#39;s landing pages. Only its own screen plots page content, and a page costs ~300 embeddings, so this is opt-in. | [optional] |

### Return type

[**\FlowHunt\Model\SemanticMapRegenerateResponse**](../Model/SemanticMapRegenerateResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `replaceChatgptAdsCustomAudienceMembers()`

```php
replaceChatgptAdsCustomAudienceMembers($audience_id, $workspace_id, $chat_gpt_ads_custom_audience_replace_request): \FlowHunt\Model\ChatGPTAdsCustomAudienceOperationResponse
```

Replace Chatgpt Ads Custom Audience Members

Replace every audience member from an uploaded identifier file.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$audience_id = 'audience_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_custom_audience_replace_request = new \FlowHunt\Model\ChatGPTAdsCustomAudienceReplaceRequest(); // \FlowHunt\Model\ChatGPTAdsCustomAudienceReplaceRequest

try {
    $result = $apiInstance->replaceChatgptAdsCustomAudienceMembers($audience_id, $workspace_id, $chat_gpt_ads_custom_audience_replace_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->replaceChatgptAdsCustomAudienceMembers: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **audience_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_custom_audience_replace_request** | [**\FlowHunt\Model\ChatGPTAdsCustomAudienceReplaceRequest**](../Model/ChatGPTAdsCustomAudienceReplaceRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ChatGPTAdsCustomAudienceOperationResponse**](../Model/ChatGPTAdsCustomAudienceOperationResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchChatgptAdsLocations()`

```php
searchChatgptAdsLocations($query, $workspace_id): array<string,mixed>
```

Search Chatgpt Ads Locations

Search targetable locations for the campaign targeting picker.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$query = 'query_example'; // string | Location name to search
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->searchChatgptAdsLocations($query, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->searchChatgptAdsLocations: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **query** | **string**| Location name to search | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

**array<string,mixed>**

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `sendChatgptAdsConversionEvents()`

```php
sendChatgptAdsConversionEvents($workspace_id, $chat_gpt_ads_conversion_events_request): array<string,mixed>
```

Send Chatgpt Ads Conversion Events

Send conversion events using the request's one-off Conversions API key.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_conversion_events_request = new \FlowHunt\Model\ChatGPTAdsConversionEventsRequest(); // \FlowHunt\Model\ChatGPTAdsConversionEventsRequest

try {
    $result = $apiInstance->sendChatgptAdsConversionEvents($workspace_id, $chat_gpt_ads_conversion_events_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->sendChatgptAdsConversionEvents: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_conversion_events_request** | [**\FlowHunt\Model\ChatGPTAdsConversionEventsRequest**](../Model/ChatGPTAdsConversionEventsRequest.md)|  | |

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

## `setChatgptAdsEntityStatus()`

```php
setChatgptAdsEntityStatus($resource, $resource_id, $workspace_id, $chat_gpt_ads_status_request): array<string,mixed>
```

Set Chatgpt Ads Entity Status

Activate, pause or archive one campaign, ad group or ad.  Declared before the entity read below so the two-segment GET route cannot swallow this path.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$resource = 'resource_example'; // string
$resource_id = 'resource_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_status_request = new \FlowHunt\Model\ChatGPTAdsStatusRequest(); // \FlowHunt\Model\ChatGPTAdsStatusRequest

try {
    $result = $apiInstance->setChatgptAdsEntityStatus($resource, $resource_id, $workspace_id, $chat_gpt_ads_status_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->setChatgptAdsEntityStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **resource** | **string**|  | |
| **resource_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_status_request** | [**\FlowHunt\Model\ChatGPTAdsStatusRequest**](../Model/ChatGPTAdsStatusRequest.md)|  | |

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

## `submitChatgptAdsBulkJob()`

```php
submitChatgptAdsBulkJob($workspace_id, $chat_gpt_ads_bulk_job_request): array<string,mixed>
```

Submit Chatgpt Ads Bulk Job

Submit a bulk mutation job, or dry-run it.  Dry run by default: a job that changes live advertising state has to ask.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_bulk_job_request = new \FlowHunt\Model\ChatGPTAdsBulkJobRequest(); // \FlowHunt\Model\ChatGPTAdsBulkJobRequest

try {
    $result = $apiInstance->submitChatgptAdsBulkJob($workspace_id, $chat_gpt_ads_bulk_job_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->submitChatgptAdsBulkJob: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_bulk_job_request** | [**\FlowHunt\Model\ChatGPTAdsBulkJobRequest**](../Model/ChatGPTAdsBulkJobRequest.md)|  | |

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

## `suggestChatgptAdGroupHints()`

```php
suggestChatgptAdGroupHints($ad_group_id, $domain_id, $workspace_id): \FlowHunt\Model\ChatGPTAdsHintSuggestionsResponse
```

Suggest Chatgpt Ad Group Hints

Fan-out queries from the domain's tracked prompts, minus existing hints.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$ad_group_id = 'ad_group_id_example'; // string
$domain_id = 'domain_id_example'; // string | AmICited domain whose prompts to use
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->suggestChatgptAdGroupHints($ad_group_id, $domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->suggestChatgptAdGroupHints: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ad_group_id** | **string**|  | |
| **domain_id** | **string**| AmICited domain whose prompts to use | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\ChatGPTAdsHintSuggestionsResponse**](../Model/ChatGPTAdsHintSuggestionsResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateChatgptAd()`

```php
updateChatgptAd($ad_id, $workspace_id, $chat_gpt_ads_ad_update_request): array<string,mixed>
```

Update Chatgpt Ad

Change an ad's name, or replace its creative.  A creative edit needs title, body and target URL together, keeps the current image unless a new `image_url` is supplied, and returns the ad to review — so it stops serving until it is approved again.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$ad_id = 'ad_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_ad_update_request = new \FlowHunt\Model\ChatGPTAdsAdUpdateRequest(); // \FlowHunt\Model\ChatGPTAdsAdUpdateRequest

try {
    $result = $apiInstance->updateChatgptAd($ad_id, $workspace_id, $chat_gpt_ads_ad_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->updateChatgptAd: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ad_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_ad_update_request** | [**\FlowHunt\Model\ChatGPTAdsAdUpdateRequest**](../Model/ChatGPTAdsAdUpdateRequest.md)|  | |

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

## `updateChatgptAdGroup()`

```php
updateChatgptAdGroup($ad_group_id, $workspace_id, $chat_gpt_ads_ad_group_update_request): array<string,mixed>
```

Update Chatgpt Ad Group

Change an ad group's name, description, bid or context hints.  The bid needs both `billing_event_type` and `max_bid_micros`; the API rejects either on its own. An ad group cannot be moved to another campaign.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$ad_group_id = 'ad_group_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_ad_group_update_request = new \FlowHunt\Model\ChatGPTAdsAdGroupUpdateRequest(); // \FlowHunt\Model\ChatGPTAdsAdGroupUpdateRequest

try {
    $result = $apiInstance->updateChatgptAdGroup($ad_group_id, $workspace_id, $chat_gpt_ads_ad_group_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->updateChatgptAdGroup: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ad_group_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_ad_group_update_request** | [**\FlowHunt\Model\ChatGPTAdsAdGroupUpdateRequest**](../Model/ChatGPTAdsAdGroupUpdateRequest.md)|  | |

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

## `updateChatgptAdGroupContextHints()`

```php
updateChatgptAdGroupContextHints($ad_group_id, $workspace_id, $chat_gpt_ads_context_hints_request): \FlowHunt\Model\ChatGPTAdsEntitiesResponse
```

Update Chatgpt Ad Group Context Hints

Replace an ad group's context hints.  Changes targeting on live ads. The API replaces the whole array, so the body is the complete desired list — adding, editing and removing are one call.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$ad_group_id = 'ad_group_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_context_hints_request = new \FlowHunt\Model\ChatGPTAdsContextHintsRequest(); // \FlowHunt\Model\ChatGPTAdsContextHintsRequest

try {
    $result = $apiInstance->updateChatgptAdGroupContextHints($ad_group_id, $workspace_id, $chat_gpt_ads_context_hints_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->updateChatgptAdGroupContextHints: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ad_group_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_context_hints_request** | [**\FlowHunt\Model\ChatGPTAdsContextHintsRequest**](../Model/ChatGPTAdsContextHintsRequest.md)|  | |

### Return type

[**\FlowHunt\Model\ChatGPTAdsEntitiesResponse**](../Model/ChatGPTAdsEntitiesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateChatgptAdsCampaign()`

```php
updateChatgptAdsCampaign($campaign_id, $workspace_id, $chat_gpt_ads_campaign_update_request): array<string,mixed>
```

Update Chatgpt Ads Campaign

Change a campaign's name, description, budget, schedule or targeting.  Only the fields present in the body are touched. Bidding type and product-feed mode are fixed at creation — the API rejects both on update.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$campaign_id = 'campaign_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_campaign_update_request = new \FlowHunt\Model\ChatGPTAdsCampaignUpdateRequest(); // \FlowHunt\Model\ChatGPTAdsCampaignUpdateRequest

try {
    $result = $apiInstance->updateChatgptAdsCampaign($campaign_id, $workspace_id, $chat_gpt_ads_campaign_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->updateChatgptAdsCampaign: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **campaign_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_campaign_update_request** | [**\FlowHunt\Model\ChatGPTAdsCampaignUpdateRequest**](../Model/ChatGPTAdsCampaignUpdateRequest.md)|  | |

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

## `updateChatgptAdsFeedProducts()`

```php
updateChatgptAdsFeedProducts($feed_id, $workspace_id, $chat_gpt_ads_feed_products_update_request): array<string,mixed>
```

Update Chatgpt Ads Feed Products

Update product fields in an account feed.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$feed_id = 'feed_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$chat_gpt_ads_feed_products_update_request = new \FlowHunt\Model\ChatGPTAdsFeedProductsUpdateRequest(); // \FlowHunt\Model\ChatGPTAdsFeedProductsUpdateRequest

try {
    $result = $apiInstance->updateChatgptAdsFeedProducts($feed_id, $workspace_id, $chat_gpt_ads_feed_products_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->updateChatgptAdsFeedProducts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **feed_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **chat_gpt_ads_feed_products_update_request** | [**\FlowHunt\Model\ChatGPTAdsFeedProductsUpdateRequest**](../Model/ChatGPTAdsFeedProductsUpdateRequest.md)|  | |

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

## `uploadChatgptAdsCreative()`

```php
uploadChatgptAdsCreative($workspace_id, $file): array<string,mixed>
```

Upload Chatgpt Ads Creative

Upload a creative image from the browser and return its `file_id`.  The multipart counterpart to passing an `image_url`: the file goes to the API from here, because the key that signs the upload never reaches the browser. The returned `file_id` is what an ad create or edit then references.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$file = '/path/to/file.txt'; // \SplFileObject | Creative image: PNG, JPEG or WEBP

try {
    $result = $apiInstance->uploadChatgptAdsCreative($workspace_id, $file);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->uploadChatgptAdsCreative: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **file** | **\SplFileObject****\SplFileObject**| Creative image: PNG, JPEG or WEBP | |

### Return type

**array<string,mixed>**

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `uploadChatgptAdsCustomAudienceFile()`

```php
uploadChatgptAdsCustomAudienceFile($workspace_id, $file): \FlowHunt\Model\ChatGPTAdsCustomAudienceUploadResponse
```

Upload Chatgpt Ads Custom Audience File

Upload audience identifiers and return the metadata needed by create.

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


$apiInstance = new FlowHunt\Api\AmICitedChatGPTAdsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$file = '/path/to/file.txt'; // \SplFileObject | Audience identifier file

try {
    $result = $apiInstance->uploadChatgptAdsCustomAudienceFile($workspace_id, $file);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedChatGPTAdsApi->uploadChatgptAdsCustomAudienceFile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **file** | **\SplFileObject****\SplFileObject**| Audience identifier file | |

### Return type

[**\FlowHunt\Model\ChatGPTAdsCustomAudienceUploadResponse**](../Model/ChatGPTAdsCustomAudienceUploadResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
