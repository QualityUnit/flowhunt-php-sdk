# # AmICitedEshopCustomCostUpsertRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cost_id** | **string** |  | [optional]
**name** | **string** |  |
**cost_type** | [**\FlowHunt\Model\CustomCostType**](CustomCostType.md) |  |
**recurrence** | [**\FlowHunt\Model\CostRecurrence**](CostRecurrence.md) |  | [optional]
**amount_micros** | **int** | Integer micros, so a cent survives the round trip |
**currency_code** | **string** |  | [optional]
**effective_from** | **\DateTime** |  |
**effective_to** | **\DateTime** |  |
**channel_id** | **string** |  | [optional]
**sub_label** | **string** |  | [optional]
**delivery_from** | **\DateTime** |  | [optional]
**delivery_to** | **\DateTime** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
