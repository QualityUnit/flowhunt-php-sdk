# # AmICitedEshopKpiDeckResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**\FlowHunt\Model\AmICitedEshopKpiValuesResponse**](AmICitedEshopKpiValuesResponse.md) |  |
**previous** | [**\FlowHunt\Model\AmICitedEshopKpiValuesResponse**](AmICitedEshopKpiValuesResponse.md) |  |
**changes** | [**array<string,\FlowHunt\Model\AvgPositionsValue>**](AvgPositionsValue.md) | Percentage change per figure. Null where either side is missing, or where the baseline was zero -- a change from nothing is not a percentage. |
**sparklines** | **array<string,float[]>** | One value per day the window actually holds. Days with no mart row are absent rather than zero-filled, so a quiet day does not draw as a collapse. |
**currency_code** | **string** |  |
**has_ad_data** | **bool** |  |
**has_comparison** | **bool** |  |
**margin_is_estimate** | **bool** | Whether profit and the three margins rest on assumed costs: the shop has no cost inputs, or some revenue in the window has no purchase cost and took the assumed margin. The figures are estimates then. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
