# # UptimeOverviewResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**\FlowHunt\Model\MetricAvailability**](MetricAvailability.md) |  |
**window_days** | **int** |  | [optional] [default to 30]
**percentage** | **float** |  | [optional]
**eligible_checks** | **int** |  | [optional] [default to 0]
**reachable_checks** | **int** |  | [optional] [default to 0]
**degraded_checks** | **int** |  | [optional] [default to 0]
**enabled_count** | **int** |  | [optional] [default to 0]
**down_count** | **int** |  | [optional] [default to 0]
**degraded_count** | **int** |  | [optional] [default to 0]
**paused_credits_count** | **int** |  | [optional] [default to 0]
**start** | **\DateTime** |  | [optional]
**end** | **\DateTime** |  | [optional]
**days** | [**\FlowHunt\Model\UptimeDayOverviewResponse[]**](UptimeDayOverviewResponse.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
