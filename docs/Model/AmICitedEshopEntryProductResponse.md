# # AmICitedEshopEntryProductResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**retention_by_entry_product** | [**\FlowHunt\Model\AmICitedEshopEntryProductCohort[]**](AmICitedEshopEntryProductCohort.md) |  |
**top_entry_products** | [**\FlowHunt\Model\AmICitedEshopEntryProductCohort[]**](AmICitedEshopEntryProductCohort.md) | Ranked by repeat rate, capped at 20. |
**time_to_second_order** | [**\FlowHunt\Model\AmICitedEshopTimeToSecondOrder[]**](AmICitedEshopTimeToSecondOrder.md) |  |
**entry_funnel** | [**\FlowHunt\Model\AmICitedEshopEntryFunnel**](AmICitedEshopEntryFunnel.md) |  |
**refill_timing** | [**\FlowHunt\Model\AmICitedEshopRefillCohortTiming**](AmICitedEshopRefillCohortTiming.md) |  |
**refill_buckets** | [**\FlowHunt\Model\AmICitedEshopRefillBucket[]**](AmICitedEshopRefillBucket.md) |  |
**paid_eligibility** | [**\FlowHunt\Model\AmICitedEshopPaidEligibility[]**](AmICitedEshopPaidEligibility.md) |  |
**same_item_repeat** | [**\FlowHunt\Model\AmICitedEshopSameItemRepeat[]**](AmICitedEshopSameItemRepeat.md) |  |
**purchase_frequency** | [**\FlowHunt\Model\AmICitedEshopPurchaseFrequencyBucket[]**](AmICitedEshopPurchaseFrequencyBucket.md) |  |
**earliest_covered_date** | **\DateTime** |  |
**observation_end** | **\DateTime** |  |
**minimum_cohort_size** | **int** |  |
**minimum_sample_size** | **int** | Acquired customers an entry product needs before its repeat rate is ranked; smaller cohorts are listed after the ranked ones. |
**entry_bucket_bounds_micros** | **int[]** |  |
**currency_code** | **string** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
