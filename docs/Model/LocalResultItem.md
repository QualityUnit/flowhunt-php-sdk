# # LocalResultItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **string** |  | [optional]
**prompt** | **string** | Prompt text. |
**engine** | [**\FlowHunt\Model\LocalResultEngine**](LocalResultEngine.md) | Engine that answered. |
**country** | **string** | ISO alpha-2 country the check ran from. |
**checked_at** | **\DateTime** | When the check ran; a naive value is read as UTC. |
**status** | [**\FlowHunt\Model\LocalResultStatus**](LocalResultStatus.md) | How the check ended. |
**reason** | **string** |  | [optional]
**answer** | **string** |  | [optional]
**sources** | [**\FlowHunt\Model\LocalResultSource[]**](LocalResultSource.md) | Links the answer cited. | [optional]
**fan_out_queries** | **string[]** | Search queries observed for this engine&#39;s answer. | [optional]
**organic_results** | [**\FlowHunt\Model\LocalResultSource[]**](LocalResultSource.md) |  | [optional]
**brand** | [**\FlowHunt\Model\LocalResultBrandMention**](LocalResultBrandMention.md) |  | [optional]
**domain** | [**\FlowHunt\Model\LocalResultDomainMention**](LocalResultDomainMention.md) |  | [optional]
**competitors** | [**\FlowHunt\Model\LocalResultCompetitorMention[]**](LocalResultCompetitorMention.md) | Competitors the answer names. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
