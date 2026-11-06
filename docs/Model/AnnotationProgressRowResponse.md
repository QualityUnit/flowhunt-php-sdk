# # AnnotationProgressRowResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expectation_id** | **string** |  |
**checkpoint_id** | **string** |  |
**metric_key** | **string** |  |
**metric_label** | **string** |  |
**unit** | [**\FlowHunt\Model\AppDomainAmicitedAnnotationsEnumsMetricUnit**](AppDomainAmicitedAnnotationsEnumsMetricUnit.md) |  |
**channel** | [**\FlowHunt\Model\AppDomainAmicitedAnnotationsEnumsMetricChannel**](AppDomainAmicitedAnnotationsEnumsMetricChannel.md) |  |
**operator** | [**\FlowHunt\Model\ExpectationOperator**](ExpectationOperator.md) |  |
**target_type** | [**\FlowHunt\Model\ExpectationTargetType**](ExpectationTargetType.md) |  |
**target_value** | **string** |  |
**condition** | **string** |  |
**event_date** | **\DateTime** |  |
**evaluate_on** | **\DateTime** |  |
**days_elapsed** | **int** |  |
**days_total** | **int** |  |
**days_remaining** | **int** |  |
**data_complete_to** | **\DateTime** |  |
**baseline_start** | **\DateTime** |  |
**baseline_end** | **\DateTime** |  |
**series_start** | **\DateTime** |  |
**checkpoints** | [**\FlowHunt\Model\AnnotationProgressCheckpointResponse[]**](AnnotationProgressCheckpointResponse.md) |  |
**baseline_value** | **string** |  | [optional]
**current_value** | **string** |  | [optional]
**current_delta_absolute** | **string** |  | [optional]
**current_delta_percent** | **string** |  | [optional]
**reference_delta_percent** | **string** |  | [optional]
**net_delta_percent** | **string** |  | [optional]
**required_delta_percent** | **string** |  | [optional]
**pace_ratio** | **string** |  | [optional]
**target_value_absolute** | **string** |  | [optional]
**projection** | [**\FlowHunt\Model\AnnotationProgressProjectionResponse**](AnnotationProgressProjectionResponse.md) |  | [optional]
**projection_unavailable_reason** | **string** |  | [optional]
**daily_series** | [**\FlowHunt\Model\AnnotationProgressDailyPointResponse[]**](AnnotationProgressDailyPointResponse.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
