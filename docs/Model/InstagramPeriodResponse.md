# # InstagramPeriodResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**summed** | [**array<string,\FlowHunt\Model\SummedValue>**](SummedValue.md) | Action counts summed over the window: views, total_interactions, likes, comments, shares, saves, replies, profile_links_taps, follows, unfollows |
**daily_average** | [**array<string,\FlowHunt\Model\AvgPositionsValue>**](AvgPositionsValue.md) | Unique counts averaged per stored day, since unique people cannot be added up across days: reach, accounts_engaged |
**followers_change** | **int** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
