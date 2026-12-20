# # AmICitedLocalResultOutcomeItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index** | **int** | Position of the result in the request. |
**outcome** | **string** | &#x60;created&#x60; stored a new answer, &#x60;updated&#x60; replaced that day&#39;s answer, &#x60;unchanged&#x60; matched what is already stored, &#x60;rejected&#x60; was not stored (see &#x60;error_code&#x60;). |
**prompt_id** | **string** |  | [optional]
**prompt_created** | **bool** | The prompt did not exist and was created for this result. | [optional] [default to false]
**response_id** | **string** |  | [optional]
**error_code** | **string** |  | [optional]
**error** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
