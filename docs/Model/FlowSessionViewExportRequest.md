# # FlowSessionViewExportRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**chatbot_id** | **string** |  | [optional]
**flow_id** | **string** |  | [optional]
**tags** | **string[]** |  | [optional]
**limit** | **int** |  | [optional]
**created_at_filter** | **array<string,mixed>** |  | [optional]
**last_message_at_filter** | **array<string,mixed>** |  | [optional]
**duration_filter** | **array<string,mixed>** |  | [optional]
**msg_count_filter** | **int** |  | [optional]
**credits_filter** | **array<string,mixed>** |  | [optional]
**chatbot_name** | **string** |  | [optional]
**flow_name** | **string** |  | [optional]
**ipaddress_filter** | **array<string,mixed>** |  | [optional]
**pagination** | [**\FlowHunt\Model\Pagination**](Pagination.md) |  | [optional]
**stable_session_cursor** | **bool** | Use session_id as the unique cursor tie-breaker. When enabled, pagination.scroll_id must be the last returned session_id. | [optional] [default to false]
**positive_feedback** | **int** |  | [optional]
**negative_feedback** | **int** |  | [optional]
**error_message** | **int** |  | [optional]
**status_filter** | **string** |  | [optional]
**escalated_filter** | **bool** |  | [optional]
**exclude_tags** | **string[]** |  | [optional]
**columns** | [**\FlowHunt\Model\FlowSessionExportColumn[]**](FlowSessionExportColumn.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
