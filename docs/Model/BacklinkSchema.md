# # BacklinkSchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backlink_id** | **string** |  |
**domain_id** | **string** |  |
**source_url** | **string** |  |
**destination_url** | **string** |  |
**note** | **string** |  | [optional]
**check_interval_seconds** | **int** |  |
**source_metrics** | [**\FlowHunt\Model\BacklinkSourceMetricsSummarySchema**](BacklinkSourceMetricsSummarySchema.md) |  | [optional]
**source_metrics_state** | [**\FlowHunt\Model\SourceMetricsState**](SourceMetricsState.md) |  | [optional]
**render_with_browser** | **bool** |  | [optional] [default to false]
**last_check_method** | **string** |  | [optional]
**enabled** | **bool** |  |
**current_status** | **string** |  |
**consecutive_failures** | **int** |  |
**anchor_text** | **string** |  | [optional]
**rel_attributes** | **string[]** |  | [optional]
**issues** | **string[]** |  | [optional]
**source_status_code** | **int** |  | [optional]
**destination_status_code** | **int** |  | [optional]
**destination_final_url** | **string** |  | [optional]
**relevancy_score** | **float** |  | [optional]
**last_error** | **string** |  | [optional]
**link_created_at** | **\DateTime** |  | [optional]
**first_seen_at** | **\DateTime** |  | [optional]
**last_seen_at** | **\DateTime** |  | [optional]
**lost_at** | **\DateTime** |  | [optional]
**last_checked_at** | **\DateTime** |  | [optional]
**next_check_at** | **\DateTime** |  | [optional]
**created_at** | **\DateTime** |  |
**updated_at** | **\DateTime** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
