# # FreshnessDaySchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  |
**day** | **\DateTime** |  |
**url_total** | **int** |  |
**added_count** | **int** |  | [optional]
**removed_count** | **int** |  | [optional]
**unchanged_count** | **int** |  | [optional]
**lastmod_changed_count** | **int** |  | [optional]
**lastmod_coverage** | **float** |  | [optional] [default to 0.0]
**median_lastmod_age_days** | **float** |  | [optional]
**stale_share_365d** | **float** |  | [optional]
**status** | **string** |  | [optional] [default to 'ok']
**is_baseline** | **bool** |  | [optional] [default to false]
**truncated** | **bool** |  | [optional] [default to false]
**suspect_drop** | **bool** |  | [optional] [default to false]
**fetch_error** | **string** |  | [optional]
**freshness_index** | **float** |  | [optional]
**freshness_confidence** | **float** |  | [optional] [default to 0.0]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
