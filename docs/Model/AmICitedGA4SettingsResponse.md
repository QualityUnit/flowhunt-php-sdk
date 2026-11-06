# # AmICitedGA4SettingsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  |
**domain_id** | **string** |  |
**retention_days** | **int** |  |
**default_retention_days** | **int** |  | [optional] [default to 396]
**attribution_lookback_days** | **int** |  |
**conversion_count_tolerance** | **int** |  |
**revenue_tolerance_micros** | **int** |  |
**ad_cost_tolerance_micros** | **int** |  |
**direct_unattributed_share_move_threshold** | **float** |  |
**default_conversion_count_tolerance** | **int** |  | [optional] [default to 0]
**default_revenue_tolerance_micros** | **int** |  | [optional] [default to 1]
**default_ad_cost_tolerance_micros** | **int** |  | [optional] [default to 1]
**default_direct_unattributed_share_move_threshold** | **float** |  | [optional] [default to 0.15]
**default_attribution_lookback_days** | **int** |  | [optional] [default to 90]
**stored_row_count** | **int** |  | [optional]
**estimated_logical_bytes** | **int** |  | [optional]
**retained_fields** | **string[]** |  |
**personal_data_fields** | [**\FlowHunt\Model\AmICitedGA4PersonalDataField[]**](AmICitedGA4PersonalDataField.md) |  |
**leftover_event_params** | **string** |  |
**dropped_data** | **string** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
