# # AmICitedInvisibleWinnerRowResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword_norm** | **string** |  |
**keyword_raw** | **string** |  |
**position** | **float** |  |
**clicks** | **int** |  |
**impressions** | **int** |  |
**prompts** | [**\FlowHunt\Model\AmICitedMatchedPromptResponse[]**](AmICitedMatchedPromptResponse.md) |  | [optional]
**runs** | **int** |  |
**cited_runs** | **int** |  |
**citation_rate** | **float** |  | [optional]
**citation_rate_low** | **float** |  | [optional]
**citation_rate_high** | **float** |  | [optional]
**sufficient_runs** | **bool** |  |
**previous_citation_rate** | **float** |  | [optional]
**citation_rate_change** | **float** |  | [optional]
**by_provider** | [**\FlowHunt\Model\AmICitedProviderCitationRateResponse[]**](AmICitedProviderCitationRateResponse.md) |  | [optional]
**competitors** | [**\FlowHunt\Model\AmICitedCompetitorCitationResponse[]**](AmICitedCompetitorCitationResponse.md) |  | [optional]
**readiness** | [**\FlowHunt\Model\AmICitedPageReadinessResponse**](AmICitedPageReadinessResponse.md) |  |
**intent** | **string** |  | [optional]
**intent_confidence** | **float** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
