# # CompetitorBacklinksResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **string** |  |
**competitor** | **string** |  |
**fetched_at** | **string** |  | [optional]
**previous_fetched_at** | **string** |  | [optional]
**summary** | [**\FlowHunt\Model\CompetitorBacklinkSummarySchema**](CompetitorBacklinkSummarySchema.md) |  | [optional]
**sites_total** | **int** | Referring sites in the index | [optional] [default to 0]
**links_total** | **int** | Backlinks in the index | [optional] [default to 0]
**sites_limit** | **int** |  |
**links_limit** | **int** |  |
**sites** | [**\FlowHunt\Model\CompetitorReferringSiteSchema[]**](CompetitorReferringSiteSchema.md) |  | [optional]
**links** | [**\FlowHunt\Model\CompetitorLinkSchema[]**](CompetitorLinkSchema.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
