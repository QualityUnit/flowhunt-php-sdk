# # OrganicOverviewResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**\FlowHunt\Model\MetricAvailability**](MetricAvailability.md) |  |
**current** | **int** |  | [optional]
**previous** | **int** |  | [optional]
**delta_percent** | **float** |  | [optional]
**current_start** | **\DateTime** |  | [optional]
**current_end** | **\DateTime** |  | [optional]
**previous_start** | **\DateTime** |  | [optional]
**previous_end** | **\DateTime** |  | [optional]
**coverage_days_current** | **int** |  | [optional] [default to 0]
**coverage_days_previous** | **int** |  | [optional] [default to 0]
**series** | [**\FlowHunt\Model\DailyValueResponse[]**](DailyValueResponse.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
