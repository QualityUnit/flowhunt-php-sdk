# # AmICitedContentChangesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**\FlowHunt\Model\AmICitedContentChangeDateRangeResponse**](AmICitedContentChangeDateRangeResponse.md) |  |
**directory** | **string** |  |
**change_types** | **string[]** |  | [optional]
**settling_days** | **int** |  |
**sitemap_observed_since** | **\DateTime** |  | [optional]
**edits_observed_since** | **\DateTime** |  | [optional]
**impressions_observed_since** | **\DateTime** |  | [optional]
**scorecards** | [**array<string,\FlowHunt\Model\AmICitedContentChangeScorecardResponse>**](AmICitedContentChangeScorecardResponse.md) |  | [optional]
**cohorts** | [**\FlowHunt\Model\AmICitedContentChangeCohortResponse[]**](AmICitedContentChangeCohortResponse.md) |  | [optional]
**age_bands** | [**\FlowHunt\Model\AmICitedContentChangeAgeBandResponse[]**](AmICitedContentChangeAgeBandResponse.md) |  | [optional]
**directories** | [**\FlowHunt\Model\AmICitedContentChangeDirectoryResponse[]**](AmICitedContentChangeDirectoryResponse.md) |  | [optional]
**directories_total** | **int** |  | [optional] [default to 0]
**warnings** | **string[]** |  | [optional]
**impact_days** | **int** |  | [optional] [default to 0]
**timeline** | [**\FlowHunt\Model\AmICitedContentChangeTimelineDayResponse[]**](AmICitedContentChangeTimelineDayResponse.md) |  | [optional]
**impact** | [**\FlowHunt\Model\AmICitedContentChangeImpactResponse[]**](AmICitedContentChangeImpactResponse.md) |  | [optional]
**monthly_impact** | [**\FlowHunt\Model\AmICitedContentChangeMonthlyImpactResponse[]**](AmICitedContentChangeMonthlyImpactResponse.md) |  | [optional]
**impact_points** | [**\FlowHunt\Model\AmICitedContentChangeImpactPointResponse[]**](AmICitedContentChangeImpactPointResponse.md) |  | [optional]
**items** | [**\FlowHunt\Model\AmICitedContentChangeRowResponse[]**](AmICitedContentChangeRowResponse.md) |  | [optional]
**total** | **int** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
