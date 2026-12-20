# # ImprovedPromptFromHistoryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**candidates** | [**\FlowHunt\Model\AgentPromptCandidate[]**](AgentPromptCandidate.md) | Agents in this session that own an editable prompt |
**agent_id** | **string** |  | [optional]
**current_prompt** | **string** |  | [optional]
**suggested_prompt** | **string** |  | [optional]
**rationale** | **string** |  | [optional]
**status** | [**\FlowHunt\Model\SuggestionStatus**](SuggestionStatus.md) |  | [optional]
**job_id** | **string** |  | [optional]
**run_failed** | **bool** | True when &#x60;status&#x60; is FAILED because the run itself failed or timed out, so retrying is the answer and rewording the annotation is not | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
