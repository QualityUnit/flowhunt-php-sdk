# # AnnotationCheckpointResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checkpoint_id** | **string** |  |
**expectation_id** | **string** |  |
**horizon_days** | **int** |  | [optional]
**evaluate_on** | **\DateTime** |  |
**status** | [**\FlowHunt\Model\CheckpointStatus**](CheckpointStatus.md) |  |
**final_verdict** | [**\FlowHunt\Model\FinalVerdict**](FinalVerdict.md) |  | [optional]
**resolved_by_user_id** | **string** |  | [optional]
**resolved_reason** | **string** |  | [optional]
**resolved_at** | **\DateTime** |  | [optional]
**resolved_evaluation_id** | **string** |  | [optional]
**created_at** | **\DateTime** |  |
**updated_at** | **\DateTime** |  |
**latest_evaluation** | [**\FlowHunt\Model\AnnotationEvaluationResponse**](AnnotationEvaluationResponse.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
