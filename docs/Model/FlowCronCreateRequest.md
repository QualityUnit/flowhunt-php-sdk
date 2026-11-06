# # FlowCronCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**flow_id** | **string** |  |
**status** | [**\FlowHunt\Model\FlowCronStatus**](FlowCronStatus.md) |  |
**input_text** | **string** |  | [optional]
**variables** | **array<string,mixed>** |  | [optional]
**interval_settings** | **string** | Cron expression, optionally led by CRON_TZ&#x3D;&lt;IANA zone&gt;. Evaluated in UTC without the prefix. |
**cron_name** | **string** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
