# # WorkspaceUserResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **string** | User ID |
**email** | **string** | Email of the user |
**name** | **string** | Name of the user |
**avatar_url** | **string** |  | [optional]
**role** | [**\FlowHunt\Model\Role**](Role.md) | Role of the user (A - Admin, E - Editor, M - member, G - Guest) |
**activated** | **bool** | Whether the user has activated their FlowHunt account. Unactivated members can be stored as e.g. AmICited uptime alert recipients but do not receive notifications until they activate. | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
