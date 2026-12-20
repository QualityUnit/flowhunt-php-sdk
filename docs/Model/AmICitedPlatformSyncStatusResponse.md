# # AmICitedPlatformSyncStatusResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  |
**domain_id** | **string** |  |
**platform** | [**\FlowHunt\Model\AmICitedPlatform**](AmICitedPlatform.md) |  |
**state** | [**\FlowHunt\Model\AmICitedPlatformSyncState**](AmICitedPlatformSyncState.md) |  |
**eligible_cutoff** | **\DateTime** |  | [optional]
**expected_delay_days** | **int** |  | [optional]
**published_through** | **\DateTime** |  | [optional]
**last_run_at** | **string** |  | [optional]
**last_success_at** | **string** |  | [optional]
**rows_imported_last_run** | **int** |  |
**covered_from** | **\DateTime** |  | [optional]
**covered_to** | **\DateTime** |  | [optional]
**pending_from** | **\DateTime** |  | [optional]
**pending_to** | **\DateTime** |  | [optional]
**last_error** | **string** |  | [optional]
**last_note** | **string** |  | [optional]
**resumes_after_reconnect** | **bool** |  | [optional] [default to false]
**updated_at** | **string** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
