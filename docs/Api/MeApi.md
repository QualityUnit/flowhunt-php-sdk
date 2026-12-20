# FlowHunt\MeApi

All URIs are relative to http://localhost, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**completeUserOnboarding()**](MeApi.md#completeUserOnboarding) | **PATCH** /v2/users/me/onboarding | Complete User Onboarding |
| [**getUserOnboarding()**](MeApi.md#getUserOnboarding) | **GET** /v2/users/me/onboarding | Get User Onboarding |
| [**recordAffiliateReferral()**](MeApi.md#recordAffiliateReferral) | **POST** /v2/users/me/signup-source | Record Affiliate Referral |
| [**reportClientError()**](MeApi.md#reportClientError) | **POST** /v2/users/me/client-errors | Report Client Error |
| [**saveAistudioOnboardingSetup()**](MeApi.md#saveAistudioOnboardingSetup) | **PATCH** /v2/users/me/onboarding/aistudio-setup | Save Aistudio Onboarding Setup |
| [**saveAmicitedOnboardingIntegrations()**](MeApi.md#saveAmicitedOnboardingIntegrations) | **PATCH** /v2/users/me/onboarding/amicited-integrations | Save Amicited Onboarding Integrations |
| [**saveOnboardingProfile()**](MeApi.md#saveOnboardingProfile) | **PATCH** /v2/users/me/onboarding/profile | Save Onboarding Profile |


## `completeUserOnboarding()`

```php
completeUserOnboarding($complete_onboarding_request): \FlowHunt\Model\OnboardingStateResponse
```

Complete User Onboarding

Mark onboarding complete with the user's selected primary goal.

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


$apiInstance = new FlowHunt\Api\MeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$complete_onboarding_request = new \FlowHunt\Model\CompleteOnboardingRequest(); // \FlowHunt\Model\CompleteOnboardingRequest

try {
    $result = $apiInstance->completeUserOnboarding($complete_onboarding_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling MeApi->completeUserOnboarding: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **complete_onboarding_request** | [**\FlowHunt\Model\CompleteOnboardingRequest**](../Model/CompleteOnboardingRequest.md)|  | |

### Return type

[**\FlowHunt\Model\OnboardingStateResponse**](../Model/OnboardingStateResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getUserOnboarding()`

```php
getUserOnboarding(): \FlowHunt\Model\OnboardingStateResponse
```

Get User Onboarding

Return the current user's onboarding state.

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


$apiInstance = new FlowHunt\Api\MeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getUserOnboarding();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling MeApi->getUserOnboarding: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\FlowHunt\Model\OnboardingStateResponse**](../Model/OnboardingStateResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `recordAffiliateReferral()`

```php
recordAffiliateReferral($affiliate_referral_request)
```

Record Affiliate Referral

Record the caller's signup source and any affiliate referral.  The first report within the signup window claims the source, even if it is empty. An expected-user mismatch returns 409 without recording either.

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


$apiInstance = new FlowHunt\Api\MeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$affiliate_referral_request = new \FlowHunt\Model\AffiliateReferralRequest(); // \FlowHunt\Model\AffiliateReferralRequest

try {
    $apiInstance->recordAffiliateReferral($affiliate_referral_request);
} catch (Exception $e) {
    echo 'Exception when calling MeApi->recordAffiliateReferral: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **affiliate_referral_request** | [**\FlowHunt\Model\AffiliateReferralRequest**](../Model/AffiliateReferralRequest.md)|  | |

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

## `reportClientError()`

```php
reportClientError($client_error_report)
```

Report Client Error

Record a frontend crash for diagnosis; nothing is stored.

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


$apiInstance = new FlowHunt\Api\MeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$client_error_report = new \FlowHunt\Model\ClientErrorReport(); // \FlowHunt\Model\ClientErrorReport

try {
    $apiInstance->reportClientError($client_error_report);
} catch (Exception $e) {
    echo 'Exception when calling MeApi->reportClientError: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **client_error_report** | [**\FlowHunt\Model\ClientErrorReport**](../Model/ClientErrorReport.md)|  | |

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

## `saveAistudioOnboardingSetup()`

```php
saveAistudioOnboardingSetup($ai_studio_onboarding_setup_request): \FlowHunt\Model\OnboardingStateResponse
```

Save Aistudio Onboarding Setup

Record the AI Studio wizard's answers and mark that wizard finished.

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


$apiInstance = new FlowHunt\Api\MeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$ai_studio_onboarding_setup_request = new \FlowHunt\Model\AIStudioOnboardingSetupRequest(); // \FlowHunt\Model\AIStudioOnboardingSetupRequest

try {
    $result = $apiInstance->saveAistudioOnboardingSetup($ai_studio_onboarding_setup_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling MeApi->saveAistudioOnboardingSetup: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ai_studio_onboarding_setup_request** | [**\FlowHunt\Model\AIStudioOnboardingSetupRequest**](../Model/AIStudioOnboardingSetupRequest.md)|  | |

### Return type

[**\FlowHunt\Model\OnboardingStateResponse**](../Model/OnboardingStateResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `saveAmicitedOnboardingIntegrations()`

```php
saveAmicitedOnboardingIntegrations($am_i_cited_onboarding_integrations_request): \FlowHunt\Model\OnboardingStateResponse
```

Save Amicited Onboarding Integrations

Record the integrations the user picked on the AmICited wizard.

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


$apiInstance = new FlowHunt\Api\MeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$am_i_cited_onboarding_integrations_request = new \FlowHunt\Model\AmICitedOnboardingIntegrationsRequest(); // \FlowHunt\Model\AmICitedOnboardingIntegrationsRequest

try {
    $result = $apiInstance->saveAmicitedOnboardingIntegrations($am_i_cited_onboarding_integrations_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling MeApi->saveAmicitedOnboardingIntegrations: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **am_i_cited_onboarding_integrations_request** | [**\FlowHunt\Model\AmICitedOnboardingIntegrationsRequest**](../Model/AmICitedOnboardingIntegrationsRequest.md)|  | |

### Return type

[**\FlowHunt\Model\OnboardingStateResponse**](../Model/OnboardingStateResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `saveOnboardingProfile()`

```php
saveOnboardingProfile($onboarding_profile_request): \FlowHunt\Model\OnboardingStateResponse
```

Save Onboarding Profile

Record the optional phone number and \"how did you find us\" answer.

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


$apiInstance = new FlowHunt\Api\MeApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$onboarding_profile_request = new \FlowHunt\Model\OnboardingProfileRequest(); // \FlowHunt\Model\OnboardingProfileRequest

try {
    $result = $apiInstance->saveOnboardingProfile($onboarding_profile_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling MeApi->saveOnboardingProfile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **onboarding_profile_request** | [**\FlowHunt\Model\OnboardingProfileRequest**](../Model/OnboardingProfileRequest.md)|  | |

### Return type

[**\FlowHunt\Model\OnboardingStateResponse**](../Model/OnboardingStateResponse.md)

### Authorization

[APIKeyHeader](../../README.md#APIKeyHeader), [HTTPBearer](../../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
