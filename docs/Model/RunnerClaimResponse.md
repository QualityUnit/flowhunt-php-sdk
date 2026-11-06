# # RunnerClaimResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**issue_id** | **string** | The issue the runner just claimed. |
**workspace_id** | **string** |  |
**project_id** | **string** |  |
**session_id** | **string** | Flow session id linked to this run. The runner attaches its log and result comments to the same session for a unified timeline. |
**title** | **string** |  |
**description** | **string** |  | [optional]
**user_comment** | **string** |  | [optional]
**task_input** | **string** | Fully composed &#x60;[TASK MODE]&#x60; prompt the dispatcher built. The runner can pass this verbatim to its coding agent (Claude Code, Cursor, Codex) so the prompt shape is consistent with cloud runs. |
**preferred_harness** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
