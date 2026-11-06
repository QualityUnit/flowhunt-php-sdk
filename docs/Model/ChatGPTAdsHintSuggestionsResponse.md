# # ChatGPTAdsHintSuggestionsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**suggestions** | [**\FlowHunt\Model\ChatGPTAdsHintSuggestion[]**](ChatGPTAdsHintSuggestion.md) | Tracked prompts and their fan-out queries, deduplicated and excluding anything already present as a hint. | [optional]
**tracked_prompts** | **int** | Prompts tracked for this domain. | [optional] [default to 0]
**generated_any** | **bool** | Whether any fan-out has been generated yet. | [optional] [default to false]
**truncated** | **bool** | True when the list hit its 500-suggestion ceiling or the scan bound, so more may exist than are shown. | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
