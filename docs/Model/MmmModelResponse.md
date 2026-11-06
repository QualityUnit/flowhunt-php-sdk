# # MmmModelResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  |
**domain_id** | **string** |  |
**purpose** | [**\FlowHunt\Model\MmmPurpose**](MmmPurpose.md) |  |
**experimental** | **bool** |  |
**organic_channel_keys** | **string[]** |  |
**name** | **string** |  |
**outcome** | **string** |  |
**goal** | [**\FlowHunt\Model\MmmConversionGoal**](MmmConversionGoal.md) |  | [optional]
**currency** | **string** |  |
**status** | **string** |  |
**current_version_id** | **string** |  |
**history_start** | **\DateTime** |  |
**history_end** | **\DateTime** |  |
**channel_count** | **int** |  | [optional] [default to 0]
**created_at** | **\DateTime** |  |
**last_trained_at** | **\DateTime** |  | [optional]
**updated_at** | **\DateTime** |  |
**channel_mapping** | [**\FlowHunt\Model\MmmChannelMapping[]**](MmmChannelMapping.md) |  |
**readiness** | [**\FlowHunt\Model\MmmReadinessResponse**](MmmReadinessResponse.md) |  |
**current_version** | [**\FlowHunt\Model\MmmModelVersionResponse**](MmmModelVersionResponse.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
