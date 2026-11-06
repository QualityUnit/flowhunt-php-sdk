# # AnnotationSummaryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation_id** | **string** |  |
**title** | **string** |  |
**note** | **string** |  |
**category** | [**\FlowHunt\Model\AnnotationCategory**](AnnotationCategory.md) |  |
**source_key** | **string** |  | [optional]
**event_at** | **\DateTime** |  |
**scope_type** | [**\FlowHunt\Model\AnnotationScopeType**](AnnotationScopeType.md) |  |
**scope_value** | **string** |  |
**production_cost_micros** | **int** |  | [optional]
**cost_currency_code** | **string** |  | [optional]
**created_by_user_id** | **string** |  | [optional]
**created_by_name** | **string** |  | [optional]
**closed_at** | **\DateTime** |  | [optional]
**closed_verdict** | [**\FlowHunt\Model\AnnotationClosureVerdict**](AnnotationClosureVerdict.md) |  | [optional]
**closed_reason** | **string** |  | [optional]
**closed_by_name** | **string** |  | [optional]
**created_at** | **\DateTime** |  |
**updated_at** | **\DateTime** |  |
**deleted_at** | **\DateTime** |  | [optional]
**outcome** | [**\FlowHunt\Model\AnnotationOutcome**](AnnotationOutcome.md) |  |
**next_evaluate_on** | **\DateTime** |  | [optional]
**checkpoint_count** | **int** |  | [optional] [default to 0]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
