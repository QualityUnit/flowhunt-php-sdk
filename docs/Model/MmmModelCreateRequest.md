# # MmmModelCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  |
**purpose** | [**\FlowHunt\Model\MmmPurpose**](MmmPurpose.md) | Inferred from outcome when omitted. | [optional]
**outcome** | [**\FlowHunt\Model\MmmOutcome**](MmmOutcome.md) |  |
**currency** | **string** |  |
**history_start** | **\DateTime** |  |
**history_end** | **\DateTime** |  |
**channel_mapping** | [**\FlowHunt\Model\MmmChannelMapping[]**](MmmChannelMapping.md) |  |
**experimental** | **bool** |  | [optional] [default to false]
**organic_channel_keys** | **string[]** |  | [optional]
**goal** | [**\FlowHunt\Model\MmmConversionGoal**](MmmConversionGoal.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
