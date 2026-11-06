# # AmICitedGA4SettingsUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**retention_days** | **int** | Days of GA4 event history to retain (1 through 396) |
**attribution_lookback_days** | **int** | Days before conversion eligible for GA4 attribution |
**conversion_count_tolerance** | **int** | Allowed conversion-count delta | [optional] [default to 0]
**revenue_tolerance_micros** | **int** | Allowed attributed-revenue delta in micros | [optional] [default to 1]
**ad_cost_tolerance_micros** | **int** | Allowed imported ad-cost delta in micros | [optional] [default to 1]
**direct_unattributed_share_move_threshold** | **float** | Share movement that requires review | [optional] [default to 0.15]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
