# # SiteAuditVocabularyResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  |
**scan_date** | **\DateTime** |  |
**traffic_since** | **\DateTime** |  |
**traffic_until** | **\DateTime** |  |
**source** | **string** |  |
**covered_clicks** | **int** |  |
**total_clicks** | **int** |  |
**coverage** | **float** |  | [optional]
**covered_conversions** | **float** |  | [optional] [default to 0.0]
**total_conversions** | **float** |  | [optional] [default to 0.0]
**conversion_coverage** | **float** |  | [optional]
**covered_paid_clicks** | **int** |  | [optional] [default to 0]
**total_paid_clicks** | **int** |  | [optional] [default to 0]
**paid_coverage** | **float** |  | [optional]
**covered_keyword_clicks** | **int** |  | [optional] [default to 0]
**total_keyword_clicks** | **int** |  | [optional] [default to 0]
**keyword_coverage** | **float** |  | [optional]
**terms** | [**\FlowHunt\Model\SiteAuditVocabularyTermSchema[]**](SiteAuditVocabularyTermSchema.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
