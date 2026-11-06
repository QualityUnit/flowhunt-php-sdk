# # LighthouseReportResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**report_id** | **string** |  |
**domain_id** | **string** |  |
**source** | **string** |  |
**run_id** | **string** |  | [optional]
**strategy** | **string** |  |
**status** | **string** |  |
**created_at** | **\DateTime** |  |
**updated_at** | **\DateTime** |  |
**expires_at** | **\DateTime** |  |
**urls_available** | **int** |  |
**directories_available** | **int** |  |
**directories_sampled** | **int** |  |
**urls_planned** | **int** |  |
**urls_completed** | **int** |  |
**urls_failed** | **int** |  |
**error** | **string** |  | [optional]
**archived_at** | **\DateTime** |  | [optional]
**archive_error** | **string** |  | [optional]
**pages** | [**\FlowHunt\Model\LighthousePageReport[]**](LighthousePageReport.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
