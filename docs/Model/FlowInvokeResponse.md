# # FlowInvokeResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**outputs** | **mixed[]** | Agent outputs |
**credit_usage** | [**\FlowHunt\Model\FlowCreditUsage[]**](FlowCreditUsage.md) | Agent credit usage |
**ai_answer** | **string** |  | [optional]
**credits** | **float** |  | [optional]
**final** | **bool** | False while the run is still going and credits is only the spend so far; true once it finished (completed or failed) and credits is what it was charged | [optional] [default to true]
**status** | [**\FlowHunt\Model\FlowInvokeStatus**](FlowInvokeStatus.md) |  | [optional]
**error_message** | **string** |  | [optional]
**error_type** | **string** |  | [optional]
**session_id** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
