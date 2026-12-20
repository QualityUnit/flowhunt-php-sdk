# # WorkspaceInvitationResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**invitation_id** | **string** | Invitation ID |
**workspace_id** | **string** | Workspace ID |
**workspace_name** | **string** | Name of the workspace |
**kind** | [**\FlowHunt\Model\WorkspaceInvitationKind**](WorkspaceInvitationKind.md) | member: join the workspace; ownership: become its owner |
**role** | [**\FlowHunt\Model\Role**](Role.md) | Role granted on acceptance (O for ownership invitations) |
**invitee_user_id** | **string** | Invited user ID |
**invitee_email** | **string** | Email of the invited user |
**invitee_name** | **string** |  | [optional]
**invited_by_name** | **string** |  | [optional]
**invited_by_email** | **string** |  | [optional]
**created_at** | **string** | When the invitation was sent |
**expires_at** | **string** | When the invitation expires |
**expired** | **bool** | Whether the invitation has expired |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
