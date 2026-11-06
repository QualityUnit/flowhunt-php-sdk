# # ChatGPTAdsBulkOperation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**operation_id** | **string** | Unique within the job; results are matched back by it. |
**type** | **string** | One of the six documented bulk operation types. |
**input** | **array<string,mixed>** | The bulk API&#39;s own field set for this type, which is not the single-resource one: a campaign&#39;s budget is &#x60;max_budget_micros&#x60; and an ad group&#39;s bid is a flat &#x60;max_bid_micros&#x60;. |
**target_resource_id** | **string** |  | [optional]
**idempotency_key** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
