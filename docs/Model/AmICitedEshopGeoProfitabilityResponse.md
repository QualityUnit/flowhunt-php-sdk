# # AmICitedEshopGeoProfitabilityResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**countries** | [**\FlowHunt\Model\AmICitedEshopGeoProfitLine[]**](AmICitedEshopGeoProfitLine.md) |  |
**cities** | [**\FlowHunt\Model\AmICitedEshopGeoProfitLine[]**](AmICitedEshopGeoProfitLine.md) |  |
**assertions** | [**\FlowHunt\Model\AmICitedEshopConsistencyCheck[]**](AmICitedEshopConsistencyCheck.md) | Whether the geo mart still agrees with the daily mart it rolls up. |
**margin_alerts** | [**\FlowHunt\Model\AmICitedEshopMarginAlert[]**](AmICitedEshopMarginAlert.md) | Sustained runs outside the prior smoothed margin corridor. |
**smoothing_window_days** | **int** |  |
**alert_run_days** | **int** |  |
**margin_corridor_half_width** | **float** |  |
**margin_alert_status** | **string** |  |
**margin_alert_unavailable_reason** | **string** |  |
**margin_observation_count** | **int** |  |
**margin_is_estimate** | **bool** | Whether margin and contribution rest on assumed costs: the shop has no cost inputs, or some revenue in the window has no product cost. |
**currency_code** | **string** |  |
**min_orders_for_confidence** | **int** | Shown in the UI, so the guardrail is stated rather than implied. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
