# # RelationTimelineEntrySchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **string** |  |
**source_url_key** | **string** |  |
**target_url** | **string** |  |
**target_url_key** | **string** |  |
**relation** | **string** |  |
**hreflang** | **string** |  | [optional]
**source** | **string** |  |
**first_seen** | **\DateTime** |  |
**last_seen** | **\DateTime** |  |
**removed_at** | **\DateTime** |  | [optional]
**existed_at_first_audit** | **bool** |  |
**changed_on** | **\DateTime** |  | [optional]
**traffic_before** | [**\FlowHunt\Model\PageTrafficTotalsSchema**](PageTrafficTotalsSchema.md) |  | [optional]
**traffic_after** | [**\FlowHunt\Model\PageTrafficTotalsSchema**](PageTrafficTotalsSchema.md) |  | [optional]
**days_compared** | **int** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
