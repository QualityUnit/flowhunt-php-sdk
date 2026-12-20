# # LinkTargetAnchorMixResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_id** | **string** |  |
**url** | **string** |  |
**live_links** | **int** |  |
**counts** | **array<string,int>** |  |
**anchors** | [**\FlowHunt\Model\AnchorUseSchema[]**](AnchorUseSchema.md) |  |
**over_optimized** | **bool** | More than 30% exact-match anchors on five or more live links |
**recommended_type** | [**\FlowHunt\Model\AnchorType**](AnchorType.md) |  | [optional]
**recommended_text** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
