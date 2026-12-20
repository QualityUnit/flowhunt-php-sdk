# # UserResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **string** | User ID |
**email** | **string** | Email of the user |
**username** | **string** | Name of the user |
**is_active** | **bool** |  | [optional]
**avatar_url** | **string** |  | [optional]
**api_key_workspace_id** | **string** |  | [optional]
**product_plans** | [**array<string,\FlowHunt\Model\SubscriptionPlan>**](SubscriptionPlan.md) |  | [optional]
**billing_provider** | [**\FlowHunt\Model\BillingProvider**](BillingProvider.md) |  | [optional]
**billing_business_id** | **string** |  | [optional]
**billing_tax_id** | **string** |  | [optional]
**sudoer** | **bool** | Whether the user has superuser privileges | [optional] [default to false]
**onboarding** | [**\FlowHunt\Model\OnboardingStateResponse**](OnboardingStateResponse.md) |  | [optional]
**account_just_created** | **bool** | True on the FIRST /v2/auth/me response after account creation, false thereafter. The frontend uses this one-shot flag to fire the Trial_sign_up GTM dataLayer event exactly once per account across concurrent tabs, reloads and devices (issue #6983). Always false for internal email domains configured via TRIAL_SIGN_UP_INTERNAL_EMAIL_DOMAINS. | [optional] [default to false]
**white_label_end_user** | **bool** | True when the user has no workspace of their own and only belongs to white label workspaces as a maintainer or guest. They cannot create workspaces; the frontend hides the create-workspace controls. | [optional] [default to false]
**affiliate_referral_eligible** | **bool** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
