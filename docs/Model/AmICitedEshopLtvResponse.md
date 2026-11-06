# # AmICitedEshopLtvResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**curve** | [**\FlowHunt\Model\AmICitedEshopLtvCurvePoint[]**](AmICitedEshopLtvCurvePoint.md) |  |
**cohorts** | [**\FlowHunt\Model\AmICitedEshopLtvCohort[]**](AmICitedEshopLtvCohort.md) |  |
**bands** | [**\FlowHunt\Model\AmICitedEshopLtvBand[]**](AmICitedEshopLtvBand.md) |  |
**cuts** | [**\FlowHunt\Model\AmICitedEshopLtvCut[]**](AmICitedEshopLtvCut.md) | Lifetime value by how the customer arrived. Value always comes from the same place, so the cuts cannot total to different lifetime values. |
**lifespans** | [**\FlowHunt\Model\AmICitedEshopLtvLifespan[]**](AmICitedEshopLtvLifespan.md) |  |
**by_orders** | [**\FlowHunt\Model\AmICitedEshopLtvByOrders[]**](AmICitedEshopLtvByOrders.md) |  |
**cohort_payback** | [**\FlowHunt\Model\AmICitedEshopCohortPayback[]**](AmICitedEshopCohortPayback.md) |  |
**value_by_order_sequence** | [**\FlowHunt\Model\AmICitedEshopValueByOrderSequence[]**](AmICitedEshopValueByOrderSequence.md) | Only reached positions. Multi-order days use the day&#39;s per-order average. |
**projection** | [**\FlowHunt\Model\AmICitedEshopLtvProjection**](AmICitedEshopLtvProjection.md) | Labelled an estimate wherever it is shown. Read from every cohort in the lookback, never only the selected window. |
**customers** | **int** |  |
**average_ltv_micros** | **float** |  |
**currency_code** | **string** |  |
**mature_cohort_age_days** | **int** |  |
**observation_start** | **\DateTime** |  |
**observation_end** | **\DateTime** |  |
**acquisition_cohort_start** | **\DateTime** |  |
**acquisition_cohort_end** | **\DateTime** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
