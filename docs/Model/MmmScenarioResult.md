# # MmmScenarioResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**method** | **string** |  | [optional] [default to 'posterior_draw_response_grid_interpolation']
**baseline_spend_micros** | **int** |  |
**scenario_spend_micros** | **int** |  |
**baseline_incremental_outcome** | [**\FlowHunt\Model\CredibleInterval**](CredibleInterval.md) |  |
**scenario_incremental_outcome** | [**\FlowHunt\Model\CredibleInterval**](CredibleInterval.md) |  |
**change** | [**\FlowHunt\Model\CredibleInterval**](CredibleInterval.md) |  |
**channel_outcomes** | [**array<string,\FlowHunt\Model\CredibleInterval>**](CredibleInterval.md) |  |
**platform_outcomes** | [**array<string,\FlowHunt\Model\CredibleInterval>**](CredibleInterval.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
