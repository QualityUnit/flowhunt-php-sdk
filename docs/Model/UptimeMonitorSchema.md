# # UptimeMonitorSchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**monitor_id** | **string** |  |
**domain_id** | **string** |  |
**url** | **string** |  |
**check_interval_seconds** | **int** |  |
**enabled** | **bool** |  |
**is_homepage** | **bool** |  |
**expected_status_codes** | **string** |  |
**keyword** | **string** |  | [optional]
**keyword_must_be_absent** | **bool** |  |
**degraded_threshold_ms** | **int** |  |
**http_method** | **string** |  | [optional] [default to 'GET']
**request_headers** | **array<string,string>** |  | [optional]
**request_body** | **string** |  | [optional]
**alert_user_ids** | **string[]** |  | [optional]
**alert_channels** | [**\FlowHunt\Model\UptimeAlertChannelSchema[]**](UptimeAlertChannelSchema.md) |  | [optional]
**alert_on_degraded** | **bool** |  | [optional] [default to false]
**realert_interval_seconds** | **int** |  | [optional]
**monitor_type** | **string** |  | [optional] [default to 'http']
**tcp_host** | **string** |  | [optional]
**tcp_port** | **int** |  | [optional]
**dns_hostname** | **string** |  | [optional]
**dns_record_type** | **string** |  | [optional]
**dns_expected_values** | **string[]** |  | [optional]
**transaction_steps** | **array<string,mixed>[]** |  | [optional]
**current_status** | **string** |  |
**consecutive_failures** | **int** |  |
**current_incident_id** | **string** |  | [optional]
**last_checked_at** | **\DateTime** |  | [optional]
**next_check_at** | **\DateTime** |  | [optional]
**sla_target_pct** | **string** |  | [optional]
**badge_token** | **string** |  | [optional]
**created_at** | **\DateTime** |  |
**updated_at** | **\DateTime** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
