# # CommonCrawlHistoryEntrySchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index_id** | **string** |  | [optional] [default to '']
**index_name** | **string** |  | [optional] [default to '']
**index_from** | **string** |  | [optional]
**index_status** | **string** |  | [optional] [default to 'not_checked']
**capture_count** | **int** |  | [optional] [default to 0]
**capture_count_capped** | **bool** |  | [optional] [default to false]
**last_capture_at** | **string** |  | [optional]
**unique_url_count** | **int** |  | [optional] [default to 0]
**unique_digest_count** | **int** |  | [optional] [default to 0]
**html_count** | **int** |  | [optional] [default to 0]
**total_bytes** | **int** |  | [optional] [default to 0]
**median_bytes** | **int** |  | [optional] [default to 0]
**status_distribution** | **array<string,int>** |  | [optional]
**mime_distribution** | **array<string,int>** |  | [optional]
**language_distribution** | **array<string,int>** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
