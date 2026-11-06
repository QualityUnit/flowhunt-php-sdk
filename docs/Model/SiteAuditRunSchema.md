# # SiteAuditRunSchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  |
**domain_id** | **string** |  |
**status** | **string** |  |
**stop_reason** | **string** |  | [optional]
**url_total** | **int** |  |
**urls_planned** | **int** |  |
**urls_fetched** | **int** |  |
**urls_failed** | **int** |  |
**links_found** | **int** |  |
**quoted_micro_credits** | **int** |  |
**charged_micro_credits** | **int** |  |
**quoted_credits** | **float** |  |
**charged_credits** | **float** |  |
**current_rps** | **float** |  | [optional]
**params** | [**\FlowHunt\Model\SiteAuditParamsSchema**](SiteAuditParamsSchema.md) |  |
**scan_date** | **\DateTime** |  | [optional]
**parent_run_id** | **string** |  | [optional]
**scheduled_for** | **\DateTime** |  | [optional]
**quote_expires_at** | **\DateTime** |  | [optional]
**confirmed_at** | **\DateTime** |  | [optional]
**started_at** | **\DateTime** |  | [optional]
**finished_at** | **\DateTime** |  | [optional]
**last_progress_at** | **\DateTime** |  | [optional]
**created_at** | **\DateTime** |  |
**last_error** | **string** |  | [optional]
**progress** | **float** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
