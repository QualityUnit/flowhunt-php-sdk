# # UptimeMonitorUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**check_interval_seconds** | **int** |  | [optional]
**expected_status_codes** | **string** |  | [optional]
**keyword** | **string** |  | [optional]
**keyword_must_be_absent** | **bool** |  | [optional]
**degraded_threshold_ms** | **int** |  | [optional]
**http_method** | **string** |  | [optional]
**request_headers** | **array<string,string>** |  | [optional]
**request_body** | **string** |  | [optional]
**alert_user_ids** | **string[]** |  | [optional]
**alert_channels** | [**\FlowHunt\Model\UptimeAlertChannelRequest[]**](UptimeAlertChannelRequest.md) |  | [optional]
**alert_on_degraded** | **bool** |  | [optional]
**realert_interval_seconds** | **int** |  | [optional]
**sla_target_pct** | [**\FlowHunt\Model\SlaTargetPct**](SlaTargetPct.md) |  | [optional]
**monitor_type** | **string** |  | [optional]
**tcp_host** | **string** |  | [optional]
**tcp_port** | **int** |  | [optional]
**dns_hostname** | **string** |  | [optional]
**dns_record_type** | **string** |  | [optional]
**dns_expected_values** | **string[]** |  | [optional]
**transaction_steps** | [**\FlowHunt\Model\UptimeTransactionStepRequest[]**](UptimeTransactionStepRequest.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
