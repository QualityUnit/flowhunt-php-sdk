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
**scheduled_for** | **string** |  | [optional]
**quote_expires_at** | **string** |  | [optional]
**confirmed_at** | **string** |  | [optional]
**started_at** | **string** |  | [optional]
**finished_at** | **string** |  | [optional]
**last_progress_at** | **string** |  | [optional]
**created_at** | **string** |  |
**last_error** | **string** |  | [optional]
**progress** | **float** |  |
**pages_per_minute** | **float** |  | [optional]
**estimated_finish_at** | **string** |  | [optional]
**slowed_down** | **bool** |  | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
