# # FreshnessHostSchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  |
**is_own_domain** | **bool** |  |
**url_total** | **int** |  |
**delta_7d** | **int** |  | [optional]
**delta_30d** | **int** |  | [optional]
**added_per_day** | **float** |  | [optional]
**removed_per_day** | **float** |  | [optional]
**freshness_index** | **float** |  | [optional]
**freshness_subscores** | **array<string,float>** |  | [optional]
**freshness_confidence** | **float** |  | [optional] [default to 0.0]
**index_version** | **int** |  | [optional] [default to 1]
**lastmod_coverage** | **float** |  | [optional] [default to 0.0]
**lastmod_buckets** | **array<string,int>** |  | [optional]
**sparkline** | **int[]** |  | [optional]
**last_run_day** | **\DateTime** |  | [optional]
**data_age_days** | **int** |  | [optional] [default to 0]
**status** | **string** |  | [optional] [default to 'pending']
**has_data** | **bool** |  | [optional] [default to false]
**suspect_drop** | **bool** |  | [optional] [default to false]
**is_baseline** | **bool** |  | [optional] [default to false]
**truncated** | **bool** |  | [optional] [default to false]
**sitemaps_failed** | **int** |  | [optional] [default to 0]
**fetch_error** | **string** |  | [optional]
**next_recheck_at** | **\DateTime** |  | [optional]
**can_recheck** | **bool** |  | [optional] [default to true]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
