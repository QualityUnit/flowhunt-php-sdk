# # SessionChartsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**chatbot_id** | [**\FlowHunt\Model\ChatbotId**](ChatbotId.md) |  | [optional]
**flow_id** | [**\FlowHunt\Model\FlowId**](FlowId.md) |  | [optional]
**tags** | [**\FlowHunt\Model\Tags**](Tags.md) |  | [optional]
**limit** | [**\FlowHunt\Model\Limit**](Limit.md) |  | [optional]
**created_at_filter** | [**\FlowHunt\Model\CreatedAtFilter**](CreatedAtFilter.md) |  | [optional]
**last_message_at_filter** | [**\FlowHunt\Model\LastMessageAtFilter**](LastMessageAtFilter.md) |  | [optional]
**duration_filter** | [**\FlowHunt\Model\DurationFilter**](DurationFilter.md) |  | [optional]
**msg_count_filter** | [**\FlowHunt\Model\MsgCountFilter**](MsgCountFilter.md) |  | [optional]
**credits_filter** | [**\FlowHunt\Model\CreditsFilter**](CreditsFilter.md) |  | [optional]
**chatbot_name** | [**\FlowHunt\Model\ChatbotName**](ChatbotName.md) |  | [optional]
**flow_name** | [**\FlowHunt\Model\FlowName**](FlowName.md) |  | [optional]
**ipaddress_filter** | [**\FlowHunt\Model\IpaddressFilter**](IpaddressFilter.md) |  | [optional]
**pagination** | [**\FlowHunt\Model\SessionChartsRequestPagination**](SessionChartsRequestPagination.md) |  | [optional]
**stable_session_cursor** | **bool** | Use session_id as the unique cursor tie-breaker. When enabled, pagination.scroll_id must be the last returned session_id. | [optional] [default to false]
**positive_feedback** | [**\FlowHunt\Model\PositiveFeedback**](PositiveFeedback.md) |  | [optional]
**negative_feedback** | [**\FlowHunt\Model\NegativeFeedback**](NegativeFeedback.md) |  | [optional]
**error_message** | [**\FlowHunt\Model\ErrorMessage**](ErrorMessage.md) |  | [optional]
**status_filter** | [**\FlowHunt\Model\StatusFilter**](StatusFilter.md) |  | [optional]
**escalated_filter** | [**\FlowHunt\Model\EscalatedFilter**](EscalatedFilter.md) |  | [optional]
**exclude_tags** | [**\FlowHunt\Model\ExcludeTags**](ExcludeTags.md) |  | [optional]
**start_date** | [**\FlowHunt\Model\StartDate**](StartDate.md) |  | [optional]
**end_date** | [**\FlowHunt\Model\EndDate**](EndDate.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
