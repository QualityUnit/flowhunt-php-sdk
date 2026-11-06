# # AnnotationEvaluationResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**evaluation_id** | **string** |  |
**method_version** | **int** |  |
**baseline_start** | **\DateTime** |  |
**baseline_end** | **\DateTime** |  |
**post_start** | **\DateTime** |  |
**post_end** | **\DateTime** |  |
**baseline_value** | **string** |  | [optional]
**post_value** | **string** |  | [optional]
**delta_absolute** | **string** |  | [optional]
**delta_percent** | **string** |  | [optional]
**reference_delta_percent** | **string** |  | [optional]
**net_delta_percent** | **string** |  | [optional]
**automatic_verdict** | [**\FlowHunt\Model\FinalVerdict**](FinalVerdict.md) |  |
**inconclusive_reason** | [**\FlowHunt\Model\InconclusiveReason**](InconclusiveReason.md) |  | [optional]
**sample_size** | **int** |  | [optional]
**currency_code** | **string** |  | [optional]
**superseded_by_evaluation_id** | **string** |  | [optional]
**evaluated_at** | **\DateTime** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
