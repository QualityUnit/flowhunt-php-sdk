# # AmICitedEshopRetentionResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cohorts** | [**\FlowHunt\Model\AmICitedEshopCohortCell[]**](AmICitedEshopCohortCell.md) |  |
**mature_retention** | [**array<string,\FlowHunt\Model\AvgPositionsValue>**](AvgPositionsValue.md) | Size-weighted retention per month-since, mature cohorts only. |
**mature_cohorts** | [**\FlowHunt\Model\AmICitedEshopCohortCell[]**](AmICitedEshopCohortCell.md) | Completed cohort periods. Younger periods are absent. |
**mature_observations** | **array<string,int>** |  |
**mature_has_enough_data** | **array<string,bool>** |  |
**segments** | [**\FlowHunt\Model\AmICitedEshopSegmentTotals[]**](AmICitedEshopSegmentTotals.md) |  |
**top_customers** | [**\FlowHunt\Model\AmICitedEshopTopCustomer[]**](AmICitedEshopTopCustomer.md) |  |
**currency_code** | **string** |  |
**observation_start** | **\DateTime** |  |
**observation_end** | **\DateTime** |  |
**maturity_rule** | **string** |  |
**mature_cohort_age_days** | **int** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
