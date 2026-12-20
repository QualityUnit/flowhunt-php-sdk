# # AmICitedPromptResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **string** |  |
**workspace_id** | **string** |  |
**domain_id** | **string** |  |
**tag_id** | **string** |  | [optional]
**content** | **string** |  |
**country** | **string** |  | [optional]
**status** | [**\FlowHunt\Model\AmICitedPromptStatus**](AmICitedPromptStatus.md) |  |
**status_timestamp** | **string** |  |
**schedule** | [**\FlowHunt\Model\AmICitedPromptSchedule**](AmICitedPromptSchedule.md) |  |
**semantic_map_enabled** | **bool** |  | [optional] [default to false]
**providers** | **string[]** |  | [optional]
**collector** | **string** |  | [optional]
**search_volume** | **int** |  | [optional]
**freshness_sensitivity** | **int** |  | [optional]
**freshness_sensitivity_evidence** | [**\FlowHunt\Model\FreshnessSensitivityEvidenceResponse**](FreshnessSensitivityEvidenceResponse.md) |  | [optional]
**web_vitals_sensitivity** | [**\FlowHunt\Model\WebVitalsSensitivityResponse**](WebVitalsSensitivityResponse.md) |  | [optional]
**cpc** | **float** |  | [optional]
**competition** | **float** |  | [optional]
**volume_fetched_at** | **string** |  | [optional]
**created_at** | **string** |  |
**updated_at** | **string** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
