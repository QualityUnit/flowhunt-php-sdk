# # UptimeMonitorCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [optional]
**check_interval_seconds** | **int** |  | [optional]
**expected_status_codes** | **string** |  | [optional] [default to '2xx']
**keyword** | **string** |  | [optional]
**keyword_must_be_absent** | **bool** |  | [optional] [default to false]
**degraded_threshold_ms** | **int** |  | [optional] [default to 3000]
**http_method** | **string** |  | [optional] [default to 'GET']
**request_headers** | **array<string,string>** |  | [optional]
**request_body** | **string** |  | [optional]
**alert_user_ids** | **string[]** |  | [optional]
**alert_channels** | [**\FlowHunt\Model\UptimeAlertChannelRequest[]**](UptimeAlertChannelRequest.md) |  | [optional]
**alert_on_degraded** | **bool** |  | [optional] [default to false]
**realert_interval_seconds** | **int** |  | [optional]
**sla_target_pct** | [**\FlowHunt\Model\SlaTargetPct**](SlaTargetPct.md) |  | [optional]
**monitor_type** | **string** |  | [optional] [default to 'http']
**tcp_host** | **string** |  | [optional]
**tcp_port** | **int** |  | [optional]
**dns_hostname** | **string** |  | [optional]
**dns_record_type** | **string** |  | [optional]
**dns_expected_values** | **string[]** |  | [optional]
**transaction_steps** | [**\FlowHunt\Model\UptimeTransactionStepRequest[]**](UptimeTransactionStepRequest.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
