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
**source_domain_rank** | **int** |  | [optional]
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
**link_created_at** | **string** |  | [optional]
**partner_id** | **string** |  | [optional]
**owner_user_id** | **string** |  | [optional]
**cost_amount** | **float** |  | [optional]
**cost_currency** | **string** |  | [optional]
**first_seen_at** | **string** |  | [optional]
**last_seen_at** | **string** |  | [optional]
**lost_at** | **string** |  | [optional]
**last_checked_at** | **string** |  | [optional]
**last_status_change_at** | **string** |  | [optional]
**next_check_at** | **string** |  | [optional]
**created_at** | **string** |  |
**updated_at** | **string** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
