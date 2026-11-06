# # AmICitedEshopCostMixResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ladder** | [**\FlowHunt\Model\AmICitedContributionLadder**](AmICitedContributionLadder.md) |  |
**days** | [**\FlowHunt\Model\AmICitedDailyCostMix[]**](AmICitedDailyCostMix.md) |  |
**revenue_trailing** | **float[]** |  |
**cm2_trailing** | **float[]** |  |
**profit_trailing** | **float[]** |  |
**corridor** | [**\FlowHunt\Model\AmICitedMarginCorridorPoint[]**](AmICitedMarginCorridorPoint.md) |  |
**revenue_buckets** | [**\FlowHunt\Model\AmICitedRevenueBucket[]**](AmICitedRevenueBucket.md) |  |
**item_count_buckets** | [**\FlowHunt\Model\AmICitedItemCountBucket[]**](AmICitedItemCountBucket.md) |  |
**currency_code** | **string** |  |
**ad_platform_costs** | [**\FlowHunt\Model\AmICitedAdPlatformCost[]**](AmICitedAdPlatformCost.md) |  |
**ad_platform_costs_reconcile** | **bool** | Whether platform spend sums to the merged ad spend total. |
**marketing_channel_costs** | [**\FlowHunt\Model\AmICitedMarketingChannelCost[]**](AmICitedMarketingChannelCost.md) | Custom marketing channels (influencers, Heureka, ...), largest first. | [optional]
**trailing_window_days** | **int** | Shown in the UI, so the smoothing window is stated rather than implied. |
**cost_comparison** | [**\FlowHunt\Model\AmICitedCostComparison[]**](AmICitedCostComparison.md) | Each cost line against the comparison window. Empty when no comparison window was requested. | [optional]
**fastest_growing_component** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
