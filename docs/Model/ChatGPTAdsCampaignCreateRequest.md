# # ChatGPTAdsCampaignCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  |
**status** | **string** | Required by the API. Defaults to paused so a create never starts spending before the campaign has been reviewed. | [optional] [default to 'paused']
**description** | **string** |  | [optional]
**lifetime_spend_limit_micros** | **int** | Lifetime budget in micros; the API&#39;s minimum is 1000000. |
**bidding_type** | **string** | impressions, clicks, or conversions. | [optional] [default to 'impressions']
**conversion_event_setting_ids** | **string[]** |  | [optional]
**mode** | **string** |  | [optional]
**product_feed_id** | **string** |  | [optional]
**idempotency_key** | **string** |  | [optional]
**location_ids** | **string[]** |  | [optional]
**custom_audience_ids** | **string[]** |  | [optional]
**excluded_custom_audience_ids** | **string[]** |  | [optional]
**start_time** | **int** |  | [optional]
**end_time** | **int** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
