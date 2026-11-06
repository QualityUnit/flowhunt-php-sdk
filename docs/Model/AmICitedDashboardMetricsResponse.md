# # AmICitedDashboardMetricsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  |
**domain_id** | **string** |  |
**domain_name** | **string** |  |
**brand_name** | **string** |  | [optional]
**range** | [**\FlowHunt\Model\AmICitedMetricsRange**](AmICitedMetricsRange.md) |  |
**kpis** | [**\FlowHunt\Model\AmICitedDashboardKpis**](AmICitedDashboardKpis.md) |  |
**platforms** | [**\FlowHunt\Model\AmICitedPlatformEntry[]**](AmICitedPlatformEntry.md) |  |
**timeseries** | [**\FlowHunt\Model\AmICitedMetricsTimeseries**](AmICitedMetricsTimeseries.md) |  |
**top_sources** | [**\FlowHunt\Model\AmICitedTopSource[]**](AmICitedTopSource.md) |  |
**competitors** | [**\FlowHunt\Model\AmICitedCompetitorEntry[]**](AmICitedCompetitorEntry.md) |  |
**cited_by_segment** | **array<string,\FlowHunt\Model\AmICitedSegmentItem[]>** |  | [optional]
**prompts** | [**\FlowHunt\Model\AmICitedPromptStat[]**](AmICitedPromptStat.md) |  |
**recent_citations** | [**\FlowHunt\Model\AmICitedRecentMention[]**](AmICitedRecentMention.md) |  |
**ribbon** | **int[]** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
