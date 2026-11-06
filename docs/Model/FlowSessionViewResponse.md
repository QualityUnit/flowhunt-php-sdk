# # FlowSessionViewResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**session_id** | **string** | Session ID |
**chatbot_id** | **string** |  | [optional]
**flow_id** | **string** | Agent ID |
**workspace_id** | **string** | Workspace ID |
**created_at** | **string** | Created at |
**last_msg_at** | **string** |  | [optional]
**msg_count** | **int** |  | [optional]
**credits** | **int** |  | [optional]
**llm_credits** | **int** |  | [optional]
**chatbot_name** | **string** |  | [optional]
**flow_name** | **string** |  | [optional]
**tags** | **string[]** |  | [optional]
**duration** | **int** |  | [optional]
**ipaddress** | **string** |  | [optional]
**url** | **string** |  | [optional]
**positive_feedback_count** | **int** |  | [optional]
**negative_feedback_count** | **int** |  | [optional]
**error_message_count** | **int** |  | [optional]
**chat_session_title** | **string** |  | [optional]
**initial_input_message** | **string** |  | [optional]
**variables** | **array<string,string>** |  | [optional]
**executed_on** | **string** |  | [optional]
**runner_id** | **string** |  | [optional]
**runner_name** | **string** |  | [optional]
**improvement_annotations** | [**\FlowHunt\Model\SessionImprovementAnnotation[]**](SessionImprovementAnnotation.md) |  | [optional]
**escalated** | **bool** | Whether the conversation was handed off to a human — true once any human_assist step ran in the session. Sessions that never escalated, including rows persisted before this existed, return false. | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
