# # MmmModelResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schema_version** | **int** |  | [optional] [default to 1]
**engine** | **string** |  | [optional] [default to 'google-meridian']
**engine_version** | **string** |  |
**model_version** | **string** |  |
**trained_at** | **\DateTime** |  |
**dataset_fingerprint** | **string** |  |
**scope** | **string** |  | [optional] [default to 'national']
**purpose** | [**\FlowHunt\Model\MmmPurpose**](MmmPurpose.md) |  | [optional]
**experimental** | **bool** |  | [optional] [default to false]
**materially_sensitive** | **bool** |  | [optional] [default to false]
**currency** | **string** |  |
**outcome** | **string** |  |
**spend_window_start** | **\DateTime** |  |
**spend_window_end** | **\DateTime** |  |
**outcome_window_start** | **\DateTime** |  |
**outcome_window_end** | **\DateTime** |  |
**carryover_convention** | **string** |  |
**assumptions** | **string[]** |  |
**diagnostics** | [**\FlowHunt\Model\MmmDiagnostics**](MmmDiagnostics.md) |  |
**prior** | [**\FlowHunt\Model\MmmPriorMetadata**](MmmPriorMetadata.md) |  | [optional]
**sensitivity** | [**\FlowHunt\Model\MmmPriorSensitivity**](MmmPriorSensitivity.md) |  | [optional]
**channel_metrics** | [**\FlowHunt\Model\ChannelMetric[]**](ChannelMetric.md) |  |
**response_curves** | [**\FlowHunt\Model\ChannelResponseCurve[]**](ChannelResponseCurve.md) |  |
**time_series** | [**\FlowHunt\Model\MmmTimePoint[]**](MmmTimePoint.md) |  |
**channel_incremental_draws** | **array<string,float[]>** |  |
**weekly_channel_incremental_draws** | **array<string,array<string,float[]>>** |  |
**response_curve_draws** | **array<string,array<string,float[]>>** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
