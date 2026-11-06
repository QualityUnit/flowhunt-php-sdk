# # ChatGPTAdsAdGroupCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_id** | **string** |  |
**name** | **string** |  |
**status** | **string** | Required by the API; paused unless asked for. | [optional] [default to 'paused']
**description** | **string** |  | [optional]
**idempotency_key** | **string** |  | [optional]
**context_hints** | **string[]** |  | [optional]
**product_set** | [**\FlowHunt\Model\ChatGPTAdsProductSet**](ChatGPTAdsProductSet.md) |  | [optional]
**billing_event_type** | **string** | impression or click — what you are billed for. | [optional] [default to 'click']
**max_bid_micros** | **int** | Bid ceiling per billed event, in micros. |
**custom_audience_bid_multipliers** | [**\FlowHunt\Model\ChatGPTAdsCustomAudienceBidMultiplier[]**](ChatGPTAdsCustomAudienceBidMultiplier.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
