# # AmICitedMarketingChannelResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel_id** | **string** |  |
**name** | **string** |  |
**kind** | **string** |  |
**ad_platform** | **string** |  | [optional]
**cost_count** | **int** | Custom costs assigned to the channel | [optional] [default to 0]
**day_count** | **int** | Days with imported daily rows | [optional] [default to 0]
**first_day** | **\DateTime** |  | [optional]
**last_day** | **\DateTime** |  | [optional]
**spend_micros** | **int** | All money recorded under the channel, invoice periods | [optional] [default to 0]
**monthly** | [**\FlowHunt\Model\AmICitedChannelSpendBucket[]**](AmICitedChannelSpendBucket.md) | Every month from the first money to the last, zeros included | [optional]
**sub_labels** | [**\FlowHunt\Model\AmICitedChannelSpendBucket[]**](AmICitedChannelSpendBucket.md) | Money per detail, largest first | [optional]
**ga4_match** | **array<string,mixed>[]** | UTM rules pairing the channel with GA4 visits; empty if none | [optional]
**ga4_total** | [**\FlowHunt\Model\AmICitedChannelGa4Bucket**](AmICitedChannelGa4Bucket.md) |  | [optional]
**ga4_monthly** | [**\FlowHunt\Model\AmICitedChannelGa4Bucket[]**](AmICitedChannelGa4Bucket.md) | Matched GA4 traffic per month | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
