# # ContentScoreSchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**score_id** | **string** |  |
**domain_id** | **string** |  |
**keyword** | **string** |  |
**country** | **string** |  |
**url** | **string** |  | [optional]
**is_draft** | **bool** |  |
**article_id** | **string** |  | [optional]
**source** | **string** |  |
**status** | **string** |  |
**error** | **string** |  | [optional]
**band** | **string** |  | [optional]
**expected_rank** | **float** |  | [optional]
**rank_band_low** | **int** |  | [optional]
**rank_band_high** | **int** |  | [optional]
**p_top3** | **float** |  | [optional]
**p_top10** | **float** |  | [optional]
**model_version** | **int** |  | [optional]
**ranking_ranges** | [**\FlowHunt\Model\ContentScoreRankingRangesSchema**](ContentScoreRankingRangesSchema.md) |  | [optional]
**created_at** | **\DateTime** |  |
**completed_at** | **\DateTime** |  | [optional]
**result** | [**\FlowHunt\Model\ContentScoreResultSchema**](ContentScoreResultSchema.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
