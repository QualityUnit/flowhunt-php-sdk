# FlowHunt\AmICitedLinkExchangeApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**analyseLinkOfferSource()**](AmICitedLinkExchangeApi.md#analyseLinkOfferSource) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/offers/analyse-source | Analyse Link Offer Source |
| [**appendLinkPartnerDomains()**](AmICitedLinkExchangeApi.md#appendLinkPartnerDomains) | **POST** /v2/amicited/link-partners/{partner_id}/offered-domains | Append Link Partner Domains |
| [**appendLinkPublicProfileDomains()**](AmICitedLinkExchangeApi.md#appendLinkPublicProfileDomains) | **POST** /v2/amicited/link-partners/public-profile/offered-domains | Append Link Public Profile Domains |
| [**createFirstLinkTarget()**](AmICitedLinkExchangeApi.md#createFirstLinkTarget) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/targets/first | Create First Link Target |
| [**createLinkPartner()**](AmICitedLinkExchangeApi.md#createLinkPartner) | **POST** /v2/amicited/link-partners | Create Link Partner |
| [**createLinkPublicProfile()**](AmICitedLinkExchangeApi.md#createLinkPublicProfile) | **POST** /v2/amicited/link-partners/public-profile | Create Link Public Profile |
| [**createLinkTarget()**](AmICitedLinkExchangeApi.md#createLinkTarget) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/targets | Create Link Target |
| [**deleteLinkPartner()**](AmICitedLinkExchangeApi.md#deleteLinkPartner) | **DELETE** /v2/amicited/link-partners/{partner_id} | Delete Link Partner |
| [**deleteLinkPartnerDomain()**](AmICitedLinkExchangeApi.md#deleteLinkPartnerDomain) | **DELETE** /v2/amicited/link-partners/{partner_id}/offered-domains/{domain} | Delete Link Partner Domain |
| [**deleteLinkPublicProfile()**](AmICitedLinkExchangeApi.md#deleteLinkPublicProfile) | **DELETE** /v2/amicited/link-partners/public-profile | Delete Link Public Profile |
| [**deleteLinkTarget()**](AmICitedLinkExchangeApi.md#deleteLinkTarget) | **DELETE** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id} | Delete Link Target |
| [**evaluateLinkOffer()**](AmICitedLinkExchangeApi.md#evaluateLinkOffer) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/offers/evaluate | Evaluate Link Offer |
| [**getLinkPartner()**](AmICitedLinkExchangeApi.md#getLinkPartner) | **GET** /v2/amicited/link-partners/{partner_id} | Get Link Partner |
| [**getLinkPublicProfile()**](AmICitedLinkExchangeApi.md#getLinkPublicProfile) | **GET** /v2/amicited/link-partners/public-profile | Get Link Public Profile |
| [**getLinkTargetAnchorMix()**](AmICitedLinkExchangeApi.md#getLinkTargetAnchorMix) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id}/anchors | Get Link Target Anchor Mix |
| [**getLinkTargetImpact()**](AmICitedLinkExchangeApi.md#getLinkTargetImpact) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id}/impact | Get Link Target Impact |
| [**listLinkPartnerPriceCurrencies()**](AmICitedLinkExchangeApi.md#listLinkPartnerPriceCurrencies) | **GET** /v2/amicited/link-partners/currencies | List Link Partner Price Currencies |
| [**listLinkPartners()**](AmICitedLinkExchangeApi.md#listLinkPartners) | **GET** /v2/amicited/link-partners | List Link Partners |
| [**listLinkTargets()**](AmICitedLinkExchangeApi.md#listLinkTargets) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/targets | List Link Targets |
| [**suggestLinkTargets()**](AmICitedLinkExchangeApi.md#suggestLinkTargets) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/target-candidates | Suggest Link Targets |
| [**updateLinkPartner()**](AmICitedLinkExchangeApi.md#updateLinkPartner) | **PATCH** /v2/amicited/link-partners/{partner_id} | Update Link Partner |
| [**updateLinkPublicProfile()**](AmICitedLinkExchangeApi.md#updateLinkPublicProfile) | **PATCH** /v2/amicited/link-partners/public-profile | Update Link Public Profile |
| [**updateLinkTarget()**](AmICitedLinkExchangeApi.md#updateLinkTarget) | **PATCH** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id} | Update Link Target |


## `analyseLinkOfferSource()`

```php
analyseLinkOfferSource($domain_id, $workspace_id, $link_offer_request): \FlowHunt\Model\LinkOfferAnalysisResponse
```

Analyse Link Offer Source

Look up the offered page's ranking; costs credits unless cached.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_offer_request = new \FlowHunt\Model\LinkOfferRequest(); // \FlowHunt\Model\LinkOfferRequest

try {
    $result = $apiInstance->analyseLinkOfferSource($domain_id, $workspace_id, $link_offer_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->analyseLinkOfferSource: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **link_offer_request** | [**\FlowHunt\Model\LinkOfferRequest**](../Model/LinkOfferRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkOfferAnalysisResponse**](../Model/LinkOfferAnalysisResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `appendLinkPartnerDomains()`

```php
appendLinkPartnerDomains($partner_id, $workspace_id, $link_partner_domains_append_request): \FlowHunt\Model\LinkPartnerSchema
```

Append Link Partner Domains

Append offered domains without replacing the partner's existing list.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$partner_id = 'partner_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_partner_domains_append_request = new \FlowHunt\Model\LinkPartnerDomainsAppendRequest(); // \FlowHunt\Model\LinkPartnerDomainsAppendRequest

try {
    $result = $apiInstance->appendLinkPartnerDomains($partner_id, $workspace_id, $link_partner_domains_append_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->appendLinkPartnerDomains: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **partner_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **link_partner_domains_append_request** | [**\FlowHunt\Model\LinkPartnerDomainsAppendRequest**](../Model/LinkPartnerDomainsAppendRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkPartnerSchema**](../Model/LinkPartnerSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `appendLinkPublicProfileDomains()`

```php
appendLinkPublicProfileDomains($workspace_id, $link_partner_domains_append_request): \FlowHunt\Model\LinkPartnerSchema
```

Append Link Public Profile Domains

Append domains to your public profile's offer.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_partner_domains_append_request = new \FlowHunt\Model\LinkPartnerDomainsAppendRequest(); // \FlowHunt\Model\LinkPartnerDomainsAppendRequest

try {
    $result = $apiInstance->appendLinkPublicProfileDomains($workspace_id, $link_partner_domains_append_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->appendLinkPublicProfileDomains: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **link_partner_domains_append_request** | [**\FlowHunt\Model\LinkPartnerDomainsAppendRequest**](../Model/LinkPartnerDomainsAppendRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkPartnerSchema**](../Model/LinkPartnerSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createFirstLinkTarget()`

```php
createFirstLinkTarget($domain_id, $workspace_id, $link_target_create_request): \FlowHunt\Model\LinkTargetSchema
```

Create First Link Target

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_target_create_request = new \FlowHunt\Model\LinkTargetCreateRequest(); // \FlowHunt\Model\LinkTargetCreateRequest

try {
    $result = $apiInstance->createFirstLinkTarget($domain_id, $workspace_id, $link_target_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->createFirstLinkTarget: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **link_target_create_request** | [**\FlowHunt\Model\LinkTargetCreateRequest**](../Model/LinkTargetCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkTargetSchema**](../Model/LinkTargetSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createLinkPartner()`

```php
createLinkPartner($workspace_id, $link_partner_create_request): \FlowHunt\Model\LinkPartnerSchema
```

Create Link Partner

Add a link partner.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_partner_create_request = new \FlowHunt\Model\LinkPartnerCreateRequest(); // \FlowHunt\Model\LinkPartnerCreateRequest

try {
    $result = $apiInstance->createLinkPartner($workspace_id, $link_partner_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->createLinkPartner: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **link_partner_create_request** | [**\FlowHunt\Model\LinkPartnerCreateRequest**](../Model/LinkPartnerCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkPartnerSchema**](../Model/LinkPartnerSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createLinkPublicProfile()`

```php
createLinkPublicProfile($workspace_id, $link_public_profile_create_request): \FlowHunt\Model\LinkPartnerSchema
```

Create Link Public Profile

Create your public profile, which every AmICited user can see.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_public_profile_create_request = new \FlowHunt\Model\LinkPublicProfileCreateRequest(); // \FlowHunt\Model\LinkPublicProfileCreateRequest

try {
    $result = $apiInstance->createLinkPublicProfile($workspace_id, $link_public_profile_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->createLinkPublicProfile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **link_public_profile_create_request** | [**\FlowHunt\Model\LinkPublicProfileCreateRequest**](../Model/LinkPublicProfileCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkPartnerSchema**](../Model/LinkPartnerSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createLinkTarget()`

```php
createLinkTarget($domain_id, $workspace_id, $link_target_create_request): \FlowHunt\Model\LinkTargetSchema
```

Create Link Target

Add a page of the domain to its priority list.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_target_create_request = new \FlowHunt\Model\LinkTargetCreateRequest(); // \FlowHunt\Model\LinkTargetCreateRequest

try {
    $result = $apiInstance->createLinkTarget($domain_id, $workspace_id, $link_target_create_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->createLinkTarget: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **link_target_create_request** | [**\FlowHunt\Model\LinkTargetCreateRequest**](../Model/LinkTargetCreateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkTargetSchema**](../Model/LinkTargetSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteLinkPartner()`

```php
deleteLinkPartner($partner_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Link Partner

Delete a link partner; their backlinks stay monitored.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$partner_id = 'partner_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->deleteLinkPartner($partner_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->deleteLinkPartner: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **partner_id** | **string**|  | |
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

## `deleteLinkPartnerDomain()`

```php
deleteLinkPartnerDomain($partner_id, $domain, $workspace_id, $is_public): \FlowHunt\Model\Completed
```

Delete Link Partner Domain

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$partner_id = 'partner_id_example'; // string
$domain = 'domain_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$is_public = false; // bool | Delete from your own public profile

try {
    $result = $apiInstance->deleteLinkPartnerDomain($partner_id, $domain, $workspace_id, $is_public);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->deleteLinkPartnerDomain: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **partner_id** | **string**|  | |
| **domain** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **is_public** | **bool**| Delete from your own public profile | [optional] [default to false] |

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

## `deleteLinkPublicProfile()`

```php
deleteLinkPublicProfile($workspace_id): \FlowHunt\Model\Completed
```

Delete Link Public Profile

Delete your public profile.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->deleteLinkPublicProfile($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->deleteLinkPublicProfile: ', $e->getMessage(), PHP_EOL;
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

## `deleteLinkTarget()`

```php
deleteLinkTarget($domain_id, $target_id, $workspace_id): \FlowHunt\Model\Completed
```

Delete Link Target

Remove a page from the priority list; its backlinks stay monitored.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$target_id = 'target_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->deleteLinkTarget($domain_id, $target_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->deleteLinkTarget: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **target_id** | **string**|  | |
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

## `evaluateLinkOffer()`

```php
evaluateLinkOffer($domain_id, $workspace_id, $link_offer_request): \FlowHunt\Model\LinkOfferEvaluationResponse
```

Evaluate Link Offer

Rank the domain's priority pages for a link from the offered page.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_offer_request = new \FlowHunt\Model\LinkOfferRequest(); // \FlowHunt\Model\LinkOfferRequest

try {
    $result = $apiInstance->evaluateLinkOffer($domain_id, $workspace_id, $link_offer_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->evaluateLinkOffer: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **link_offer_request** | [**\FlowHunt\Model\LinkOfferRequest**](../Model/LinkOfferRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkOfferEvaluationResponse**](../Model/LinkOfferEvaluationResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getLinkPartner()`

```php
getLinkPartner($partner_id, $workspace_id, $domain_id): \FlowHunt\Model\LinkPartnerSchema
```

Get Link Partner

Return one link partner with offered-domain metrics.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$partner_id = 'partner_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Owned domain used for incoming and outgoing link counts

try {
    $result = $apiInstance->getLinkPartner($partner_id, $workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->getLinkPartner: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **partner_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Owned domain used for incoming and outgoing link counts | [optional] |

### Return type

[**\FlowHunt\Model\LinkPartnerSchema**](../Model/LinkPartnerSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getLinkPublicProfile()`

```php
getLinkPublicProfile($workspace_id): \FlowHunt\Model\LinkPublicProfileResponse
```

Get Link Public Profile

Return your public link exchange profile, or null before you create it.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getLinkPublicProfile($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->getLinkPublicProfile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\LinkPublicProfileResponse**](../Model/LinkPublicProfileResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getLinkTargetAnchorMix()`

```php
getLinkTargetAnchorMix($domain_id, $target_id, $workspace_id): \FlowHunt\Model\LinkTargetAnchorMixResponse
```

Get Link Target Anchor Mix

Return the anchor mix of a priority page and the next anchor to ask for.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$target_id = 'target_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->getLinkTargetAnchorMix($domain_id, $target_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->getLinkTargetAnchorMix: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **target_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\LinkTargetAnchorMixResponse**](../Model/LinkTargetAnchorMixResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getLinkTargetImpact()`

```php
getLinkTargetImpact($domain_id, $target_id, $workspace_id, $days): \FlowHunt\Model\LinkTargetImpactResponse
```

Get Link Target Impact

Return a priority page's traffic and position beside its live links.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$target_id = 'target_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$days = 180; // int | Days back from today

try {
    $result = $apiInstance->getLinkTargetImpact($domain_id, $target_id, $workspace_id, $days);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->getLinkTargetImpact: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **target_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **days** | **int**| Days back from today | [optional] [default to 180] |

### Return type

[**\FlowHunt\Model\LinkTargetImpactResponse**](../Model/LinkTargetImpactResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listLinkPartnerPriceCurrencies()`

```php
listLinkPartnerPriceCurrencies($workspace_id): \FlowHunt\Model\LinkPartnerCurrenciesResponse
```

List Link Partner Price Currencies

Return the currencies a domain price may be quoted in.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->listLinkPartnerPriceCurrencies($workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->listLinkPartnerPriceCurrencies: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\LinkPartnerCurrenciesResponse**](../Model/LinkPartnerCurrenciesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listLinkPartners()`

```php
listLinkPartners($workspace_id, $domain_id): \FlowHunt\Model\LinkPartnerListResponse
```

List Link Partners

Return every link partner with how many links they supplied.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$domain_id = 'domain_id_example'; // string | Owned domain used for incoming and outgoing link counts

try {
    $result = $apiInstance->listLinkPartners($workspace_id, $domain_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->listLinkPartners: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **domain_id** | **string**| Owned domain used for incoming and outgoing link counts | [optional] |

### Return type

[**\FlowHunt\Model\LinkPartnerListResponse**](../Model/LinkPartnerListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listLinkTargets()`

```php
listLinkTargets($domain_id, $workspace_id): \FlowHunt\Model\LinkTargetListResponse
```

List Link Targets

Return the domain's priority pages with their link counts.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->listLinkTargets($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->listLinkTargets: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\LinkTargetListResponse**](../Model/LinkTargetListResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `suggestLinkTargets()`

```php
suggestLinkTargets($domain_id, $workspace_id): \FlowHunt\Model\LinkTargetCandidatesResponse
```

Suggest Link Targets

Propose pages close to page one that could become priority pages.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope

try {
    $result = $apiInstance->suggestLinkTargets($domain_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->suggestLinkTargets: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |

### Return type

[**\FlowHunt\Model\LinkTargetCandidatesResponse**](../Model/LinkTargetCandidatesResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateLinkPartner()`

```php
updateLinkPartner($partner_id, $workspace_id, $link_partner_update_request): \FlowHunt\Model\LinkPartnerSchema
```

Update Link Partner

Change a link partner's details.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$partner_id = 'partner_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_partner_update_request = new \FlowHunt\Model\LinkPartnerUpdateRequest(); // \FlowHunt\Model\LinkPartnerUpdateRequest

try {
    $result = $apiInstance->updateLinkPartner($partner_id, $workspace_id, $link_partner_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->updateLinkPartner: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **partner_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **link_partner_update_request** | [**\FlowHunt\Model\LinkPartnerUpdateRequest**](../Model/LinkPartnerUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkPartnerSchema**](../Model/LinkPartnerSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateLinkPublicProfile()`

```php
updateLinkPublicProfile($workspace_id, $link_partner_update_request): \FlowHunt\Model\LinkPartnerSchema
```

Update Link Public Profile

Change your public profile's details, domains, prices or visibility.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_partner_update_request = new \FlowHunt\Model\LinkPartnerUpdateRequest(); // \FlowHunt\Model\LinkPartnerUpdateRequest

try {
    $result = $apiInstance->updateLinkPublicProfile($workspace_id, $link_partner_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->updateLinkPublicProfile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **string**| Workspace scope | |
| **link_partner_update_request** | [**\FlowHunt\Model\LinkPartnerUpdateRequest**](../Model/LinkPartnerUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkPartnerSchema**](../Model/LinkPartnerSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateLinkTarget()`

```php
updateLinkTarget($domain_id, $target_id, $workspace_id, $link_target_update_request): \FlowHunt\Model\LinkTargetSchema
```

Update Link Target

Change a priority page's priority, target, monthly limit or note.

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


$apiInstance = new FlowHunt\Api\AmICitedLinkExchangeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$domain_id = 'domain_id_example'; // string
$target_id = 'target_id_example'; // string
$workspace_id = 'workspace_id_example'; // string | Workspace scope
$link_target_update_request = new \FlowHunt\Model\LinkTargetUpdateRequest(); // \FlowHunt\Model\LinkTargetUpdateRequest

try {
    $result = $apiInstance->updateLinkTarget($domain_id, $target_id, $workspace_id, $link_target_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AmICitedLinkExchangeApi->updateLinkTarget: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **domain_id** | **string**|  | |
| **target_id** | **string**|  | |
| **workspace_id** | **string**| Workspace scope | |
| **link_target_update_request** | [**\FlowHunt\Model\LinkTargetUpdateRequest**](../Model/LinkTargetUpdateRequest.md)|  | |

### Return type

[**\FlowHunt\Model\LinkTargetSchema**](../Model/LinkTargetSchema.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
