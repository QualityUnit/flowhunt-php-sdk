# # AnnotationExpectationUpsertRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expectation_id** | [**\FlowHunt\Model\ExpectationId**](ExpectationId.md) |  | [optional]
**metric_key** | **string** |  |
**channel** | [**\FlowHunt\Model\MetricChannelInput**](MetricChannelInput.md) |  |
**operator** | [**\FlowHunt\Model\ExpectationOperator**](ExpectationOperator.md) |  |
**target_type** | [**\FlowHunt\Model\ExpectationTargetType**](ExpectationTargetType.md) |  |
**target_value** | **int** |  |
**currency_code** | [**\FlowHunt\Model\CurrencyCode**](CurrencyCode.md) |  | [optional]
**dimensions** | **array<string,mixed>** |  | [optional]
**baseline_days** | **int** |  |
**detrend** | [**\FlowHunt\Model\DetrendReference**](DetrendReference.md) |  | [optional]
**checkpoints** | [**\FlowHunt\Model\AnnotationCheckpointUpsertRequest[]**](AnnotationCheckpointUpsertRequest.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
