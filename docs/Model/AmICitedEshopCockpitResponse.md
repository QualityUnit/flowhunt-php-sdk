# # AmICitedEshopCockpitResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**drivers** | [**\FlowHunt\Model\AmICitedEshopProfitDriver[]**](AmICitedEshopProfitDriver.md) |  |
**missing_components** | **string[]** |  |
**residual_micros** | **float** |  |
**total_change_micros** | **int** |  |
**previous_profit_micros** | **int** |  |
**current_profit_micros** | **int** |  |
**observation_count** | **int** |  |
**actions** | [**\FlowHunt\Model\AmICitedEshopNextAction[]**](AmICitedEshopNextAction.md) | Only rules that fired; a healthy shop is given nothing to do. |
**currency_code** | **string** |  |
**profit_windows** | [**\FlowHunt\Model\AmICitedEshopProfitWindow[]**](AmICitedEshopProfitWindow.md) |  |
**plan** | [**\FlowHunt\Model\AmICitedEshopProfitPlanComparison**](AmICitedEshopProfitPlanComparison.md) |  |
**fixed_overhead_per_day_micros** | **int** |  |
**fixed_overhead_per_day_basis** | **string** |  | [optional]
**credit_note_gross_micros** | **int** |  |
**credit_note_gross_unavailable_reason** | **string** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
