# # AnnotationCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** |  |
**note** | **string** |  | [optional] [default to '']
**category** | [**\FlowHunt\Model\AnnotationCategory**](AnnotationCategory.md) |  |
**event_at** | **\DateTime** |  |
**scope_type** | [**\FlowHunt\Model\AnnotationScopeType**](AnnotationScopeType.md) |  |
**scope_value** | **string** |  | [optional] [default to '']
**production_cost_micros** | **int** |  | [optional]
**cost_currency_code** | **string** |  | [optional]
**expectations** | [**\FlowHunt\Model\AnnotationExpectationUpsertRequest[]**](AnnotationExpectationUpsertRequest.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
