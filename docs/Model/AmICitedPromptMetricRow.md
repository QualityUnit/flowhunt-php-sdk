# # AmICitedPromptMetricRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **string** |  |
**content** | **string** |  |
**schedule** | **string** |  |
**semantic_map_enabled** | **bool** |  | [optional] [default to false]
**country** | **string** |  | [optional]
**tag_id** | **string** |  | [optional]
**providers** | **string[]** |  | [optional]
**collector** | **string** |  | [optional]
**status** | **string** |  |
**processing_status** | **string** |  |
**error_message** | **string** |  | [optional]
**runs** | **int** |  |
**citations** | **int** |  |
**share** | **float** |  |
**rank** | **int** |  | [optional]
**engines** | [**\FlowHunt\Model\AmICitedPromptEngine[]**](AmICitedPromptEngine.md) |  |
**brands** | [**\FlowHunt\Model\AmICitedPromptBrand[]**](AmICitedPromptBrand.md) |  | [optional]
**more_brands** | **int** |  | [optional] [default to 0]
**search_volume** | **int** |  | [optional]
**freshness_sensitivity** | **int** |  | [optional]
**freshness_sensitivity_evidence** | [**\FlowHunt\Model\FreshnessSensitivityEvidenceResponse**](FreshnessSensitivityEvidenceResponse.md) |  | [optional]
**web_vitals_sensitivity** | [**\FlowHunt\Model\WebVitalsSensitivityResponse**](WebVitalsSensitivityResponse.md) |  | [optional]
**intent** | **string** |  | [optional]
**intent_confidence** | **float** |  | [optional]
**cpc** | **float** |  | [optional]
**competition** | **float** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
