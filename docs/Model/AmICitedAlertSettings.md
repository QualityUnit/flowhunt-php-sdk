# # AmICitedAlertSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  | [optional] [default to true]
**clicks_drop_percent** | **int** |  | [optional] [default to 20]
**min_previous_clicks** | **int** |  | [optional] [default to 200]
**clicks_drop_scopes** | **string[]** |  | [optional]
**revenue_drop_percent** | **int** |  | [optional] [default to 20]
**revenue_comparison** | **string** |  | [optional] [default to 'previous_period']
**revenue_same_weekday_weeks** | **int** |  | [optional] [default to 4]
**keyword_top10_enabled** | **bool** |  | [optional] [default to true]
**keyword_min_impressions** | **int** |  | [optional] [default to 100]
**keyword_tracked_only** | **bool** |  | [optional] [default to false]
**ai_clicks_drop_enabled** | **bool** |  | [optional] [default to true]
**min_previous_ai_clicks** | **int** |  | [optional] [default to 50]
**hourly_drop_enabled** | **bool** |  | [optional] [default to true]
**data_health_enabled** | **bool** |  | [optional] [default to true]
**channels** | [**\FlowHunt\Model\AmICitedAlertChannels**](AmICitedAlertChannels.md) |  | [optional]
**slack_integration_id** | **string** |  | [optional]
**slack_channel_id** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
