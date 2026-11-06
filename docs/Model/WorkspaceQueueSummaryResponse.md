# # WorkspaceQueueSummaryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  |
**workspace_name** | **string** |  |
**owner_email** | **string** |  | [optional]
**owner_name** | **string** |  | [optional]
**pending_count** | **int** |  | [optional] [default to 0]
**unsubscribed** | **bool** |  | [optional] [default to false]
**earliest_next_send_at** | **\DateTime** |  | [optional]
**queued_items** | [**\FlowHunt\Model\QueuedItemResponse[]**](QueuedItemResponse.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
