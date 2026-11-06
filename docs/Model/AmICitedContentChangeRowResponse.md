# # AmICitedContentChangeRowResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **string** |  |
**page_dirpath** | **string** |  |
**change_type** | **string** |  |
**changed_on** | **\DateTime** |  |
**change_source** | **string** |  |
**age_days** | **int** |  |
**verdict** | **string** |  |
**clicks** | **int** |  |
**impressions** | **int** |  |
**position** | **float** |  | [optional]
**recent_clicks** | **int** |  | [optional] [default to 0]
**previous_clicks** | **int** |  | [optional] [default to 0]
**clicks_change** | **int** |  | [optional]
**first_impression_date** | **\DateTime** |  | [optional]
**first_click_date** | **\DateTime** |  | [optional]
**days_to_first_click** | **int** |  | [optional]
**days_impression_to_click** | **int** |  | [optional]
**restamped** | **bool** |  | [optional] [default to false]
**change_dates** | **\DateTime[]** |  | [optional]
**before_clicks** | **int** |  | [optional]
**after_clicks** | **int** |  | [optional]
**before_impressions** | **int** |  | [optional]
**after_impressions** | **int** |  | [optional]
**before_position** | **float** |  | [optional]
**after_position** | **float** |  | [optional]
**clicks_delta** | **int** |  | [optional]
**impressions_delta** | **int** |  | [optional]
**weekly** | [**\FlowHunt\Model\AmICitedContentChangeWeekResponse[]**](AmICitedContentChangeWeekResponse.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
