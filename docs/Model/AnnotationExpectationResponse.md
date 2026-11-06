# # AnnotationExpectationResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expectation_id** | **string** |  |
**metric_key** | **string** |  |
**channel** | [**\FlowHunt\Model\AppDomainAmicitedAnnotationsEnumsMetricChannel**](AppDomainAmicitedAnnotationsEnumsMetricChannel.md) |  |
**operator** | [**\FlowHunt\Model\ExpectationOperator**](ExpectationOperator.md) |  |
**target_type** | [**\FlowHunt\Model\ExpectationTargetType**](ExpectationTargetType.md) |  |
**target_value** | **string** |  |
**currency_code** | **string** |  | [optional]
**dimensions** | **array<string,mixed>** |  | [optional]
**baseline_days** | **int** |  |
**detrend** | [**\FlowHunt\Model\DetrendReference**](DetrendReference.md) |  |
**created_at** | **\DateTime** |  |
**updated_at** | **\DateTime** |  |
**checkpoints** | [**\FlowHunt\Model\AnnotationCheckpointResponse[]**](AnnotationCheckpointResponse.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
