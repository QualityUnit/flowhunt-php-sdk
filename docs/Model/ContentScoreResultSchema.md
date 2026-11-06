# # ContentScoreResultSchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**band** | **string** |  | [optional]
**expected_rank** | **float** |  | [optional]
**rank_band_80** | **int[]** |  | [optional]
**p_top3** | **float** |  | [optional]
**p_top10** | **float** |  | [optional]
**content_rank** | **int** |  | [optional]
**competitors_scored** | **int** |  |
**model_version** | **int** |  |
**snapshot_date** | **string** |  |
**page** | [**\FlowHunt\Model\ContentScorePageSchema**](ContentScorePageSchema.md) |  |
**competitors** | [**\FlowHunt\Model\ContentScoreCompetitorSchema[]**](ContentScoreCompetitorSchema.md) |  |
**questions** | **string[]** |  |
**fixes** | [**\FlowHunt\Model\ContentScoreFixSchema[]**](ContentScoreFixSchema.md) |  |
**writing_targets** | [**\FlowHunt\Model\ContentScoreTargetsSchema**](ContentScoreTargetsSchema.md) |  |
**brief** | [**\FlowHunt\Model\ContentBriefSchema**](ContentBriefSchema.md) |  | [optional]
**ai_citation** | [**\FlowHunt\Model\ContentScoreAiCitationSchema**](ContentScoreAiCitationSchema.md) |  | [optional]
**signal_comparison** | [**\FlowHunt\Model\ContentScoreSignalComparisonSchema**](ContentScoreSignalComparisonSchema.md) |  | [optional]
**ranking_ranges** | [**\FlowHunt\Model\ContentScoreRankingRangesSchema**](ContentScoreRankingRangesSchema.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
