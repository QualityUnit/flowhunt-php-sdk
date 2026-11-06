# # AmICitedDowntime

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**windows** | [**\FlowHunt\Model\AmICitedDowntimeWindow[]**](AmICitedDowntimeWindow.md) |  | [optional]
**down_minutes** | **int** |  | [optional] [default to 0]
**days** | [**\FlowHunt\Model\AmICitedDowntimeDay[]**](AmICitedDowntimeDay.md) |  | [optional]
**estimated_spend** | [**\FlowHunt\Model\AmICitedDowntimePlatformSpend[]**](AmICitedDowntimePlatformSpend.md) |  | [optional]
**estimated_spend_total_micros** | **int** | Estimate of spend that ran while the site was down, in the report currency, summed over platforms. | [optional] [default to 0]
**timezone** | **string** | Shop timezone the days and hours are read in. | [optional] [default to 'UTC']

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
