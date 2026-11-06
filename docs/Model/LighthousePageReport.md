# # LighthousePageReport

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  |
**directory** | **string** |  |
**status** | **string** |  | [optional] [default to 'queued']
**error** | **string** |  | [optional]
**fetched_at** | **\DateTime** |  | [optional]
**lighthouse_version** | **string** |  | [optional]
**final_url** | **string** |  | [optional]
**categories** | [**\FlowHunt\Model\LighthouseCategoryScores**](LighthouseCategoryScores.md) |  | [optional]
**metrics** | [**\FlowHunt\Model\LighthouseMetrics**](LighthouseMetrics.md) |  | [optional]
**field_data** | [**\FlowHunt\Model\LighthouseFieldData**](LighthouseFieldData.md) |  | [optional]
**resources** | [**\FlowHunt\Model\LighthouseResources**](LighthouseResources.md) |  | [optional]
**audits** | [**\FlowHunt\Model\LighthouseAudit[]**](LighthouseAudit.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
