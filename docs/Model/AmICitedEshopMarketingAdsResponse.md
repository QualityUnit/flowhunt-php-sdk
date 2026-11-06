# # AmICitedEshopMarketingAdsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**delivery_trend** | [**\FlowHunt\Model\AmICitedAdDeliveryPoint[]**](AmICitedAdDeliveryPoint.md) |  |
**efficiency_trend** | [**\FlowHunt\Model\AmICitedAdEfficiencyPoint[]**](AmICitedAdEfficiencyPoint.md) |  |
**daily_cpo_roas** | [**\FlowHunt\Model\AmICitedAdPeriodPerformance[]**](AmICitedAdPeriodPerformance.md) |  |
**weekly_cpo_roas** | [**\FlowHunt\Model\AmICitedAdPeriodPerformance[]**](AmICitedAdPeriodPerformance.md) |  |
**campaign_performance** | [**\FlowHunt\Model\AmICitedCampaignPerformance[]**](AmICitedCampaignPerformance.md) |  |
**campaign_spend_mix** | [**\FlowHunt\Model\AmICitedCampaignSpendShare[]**](AmICitedCampaignSpendShare.md) |  |
**hourly_ads_vs_orders** | [**\FlowHunt\Model\AmICitedHourlyAdsOrders[]**](AmICitedHourlyAdsOrders.md) |  |
**weekday_effectiveness** | [**\FlowHunt\Model\AmICitedWeekdayEffectiveness[]**](AmICitedWeekdayEffectiveness.md) |  |
**spend_buckets** | [**\FlowHunt\Model\AmICitedSpendBucketEffectiveness[]**](AmICitedSpendBucketEffectiveness.md) |  |
**spend_reconciliation** | [**\FlowHunt\Model\AmICitedSpendReconciliation[]**](AmICitedSpendReconciliation.md) |  |
**connected_ad_platforms** | **string[]** |  |
**missing_ad_platforms** | **string[]** |  |
**has_ad_data** | **bool** | Derived from connected ad platforms, not from whether rows exist. |
**currency_code** | **string** |  |
**spend_by_source** | [**\FlowHunt\Model\AmICitedMarketingSpendSourceDay[]**](AmICitedMarketingSpendSourceDay.md) | Daily spend from ad platforms, custom channels and unassigned costs. Imported channel rows replace linked costs on their dates. Absent delivery observations are null, never measured zeros. | [optional]
**ad_impact_verdict** | [**\FlowHunt\Model\AmICitedAdImpactVerdict**](AmICitedAdImpactVerdict.md) |  |
**incrementality_comparison** | [**\FlowHunt\Model\AmICitedIncrementalityComparison**](AmICitedIncrementalityComparison.md) |  |
**attribution_qa** | [**\FlowHunt\Model\AmICitedAttributionQa**](AmICitedAttributionQa.md) |  |
**ads_correlations** | [**\FlowHunt\Model\AmICitedAdsCorrelations**](AmICitedAdsCorrelations.md) |  |
**downtime** | [**\FlowHunt\Model\AmICitedDowntime**](AmICitedDowntime.md) | Site downtime in the window and the estimated ad spend that ran during it. | [optional]
**window_totals** | [**\FlowHunt\Model\AmICitedComparisonDictStrUnionIntFloatNoneType**](AmICitedComparisonDictStrUnionIntFloatNoneType.md) |  | [optional]
**delivery_trend_comparisons** | [**\FlowHunt\Model\AmICitedComparisonAmICitedAdDeliveryPoint[]**](AmICitedComparisonAmICitedAdDeliveryPoint.md) |  | [optional]
**efficiency_trend_comparisons** | [**\FlowHunt\Model\AmICitedComparisonAmICitedAdEfficiencyPoint[]**](AmICitedComparisonAmICitedAdEfficiencyPoint.md) |  | [optional]
**daily_cpo_roas_comparisons** | [**\FlowHunt\Model\AmICitedComparisonAmICitedAdPeriodPerformance[]**](AmICitedComparisonAmICitedAdPeriodPerformance.md) |  | [optional]
**weekly_cpo_roas_comparisons** | [**\FlowHunt\Model\AmICitedComparisonAmICitedAdPeriodPerformance[]**](AmICitedComparisonAmICitedAdPeriodPerformance.md) |  | [optional]
**campaign_performance_comparisons** | [**\FlowHunt\Model\AmICitedComparisonAmICitedCampaignPerformance[]**](AmICitedComparisonAmICitedCampaignPerformance.md) |  | [optional]
**campaign_spend_mix_comparisons** | [**\FlowHunt\Model\AmICitedComparisonAmICitedCampaignSpendShare[]**](AmICitedComparisonAmICitedCampaignSpendShare.md) |  | [optional]
**hourly_ads_vs_orders_comparisons** | [**\FlowHunt\Model\AmICitedComparisonAmICitedHourlyAdsOrders[]**](AmICitedComparisonAmICitedHourlyAdsOrders.md) |  | [optional]
**weekday_effectiveness_comparisons** | [**\FlowHunt\Model\AmICitedComparisonAmICitedWeekdayEffectiveness[]**](AmICitedComparisonAmICitedWeekdayEffectiveness.md) |  | [optional]
**spend_bucket_comparisons** | [**\FlowHunt\Model\AmICitedComparisonAmICitedSpendBucketEffectiveness[]**](AmICitedComparisonAmICitedSpendBucketEffectiveness.md) |  | [optional]
**spend_reconciliation_comparisons** | [**\FlowHunt\Model\AmICitedComparisonAmICitedSpendReconciliation[]**](AmICitedComparisonAmICitedSpendReconciliation.md) |  | [optional]
**per_date_comparison_unavailable_reason** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
