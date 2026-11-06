# # FlowResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Agent ID |
**name** | **string** | Agent name |
**description** | **string** | Agent description |
**flow_type** | [**\FlowHunt\Model\FlowType**](FlowType.md) | Agent type. &#x60;p&#x60; is a public agent from the FlowHunt library; &#x60;v&#x60; is a private agent that belongs to a workspace. |
**component_count** | **int** | Number of components (nodes) on the published version. Edits made in the draft are not counted until the agent is published. |
**executed_at** | **string** |  | [optional]
**category_id** | **string** |  | [optional]
**enable_cache** | **bool** | Enable cache |
**last_modified** | **string** |  | [optional]
**engine_version** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
