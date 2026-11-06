# # AnnotationReportLedgerRowResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation_id** | **string** |  |
**expectation_id** | **string** |  |
**checkpoint_id** | **string** |  |
**evaluation_id** | **string** |  |
**event_date** | **\DateTime** |  |
**evaluate_on** | **\DateTime** |  |
**title** | **string** |  |
**category** | **string** |  |
**creator** | **string** |  |
**scope_type** | **string** |  |
**scope_label** | **string** |  |
**metric_key** | **string** |  |
**metric_label** | **string** |  |
**channel** | **string** |  |
**unit** | **string** |  |
**condition** | **string** |  |
**baseline_start** | **\DateTime** |  |
**baseline_end** | **\DateTime** |  |
**post_start** | **\DateTime** |  |
**post_end** | **\DateTime** |  |
**baseline_value** | [**\FlowHunt\Model\BaselineValue**](BaselineValue.md) |  |
**post_value** | [**\FlowHunt\Model\PostValue**](PostValue.md) |  |
**delta_absolute** | [**\FlowHunt\Model\DeltaAbsolute**](DeltaAbsolute.md) |  |
**delta_percent** | [**\FlowHunt\Model\DeltaPercent**](DeltaPercent.md) |  |
**reference_delta_percent** | [**\FlowHunt\Model\ReferenceDeltaPercent**](ReferenceDeltaPercent.md) |  |
**net_delta_percent** | [**\FlowHunt\Model\NetDeltaPercent**](NetDeltaPercent.md) |  |
**checkpoint_status** | **string** |  |
**automatic_verdict** | **string** |  |
**final_verdict** | **string** |  |
**override_reason** | **string** |  |
**override_actor** | **string** |  |
**inconclusive_reason** | **string** |  |
**method_version** | **int** |  |
**sample_size** | **int** |  |
**currency_code** | **string** |  |
**production_cost_micros** | **int** |  |
**cost_currency_code** | **string** |  |
**reference_scope** | **string** |  |
**daily_series** | [**\FlowHunt\Model\AnnotationReportDailyPointResponse[]**](AnnotationReportDailyPointResponse.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
