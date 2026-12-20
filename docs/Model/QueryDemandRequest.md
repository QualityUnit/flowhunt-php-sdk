# # QueryDemandRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  |
**domain_id** | **string** |  |
**country** | **string** | ISO 3166-1 alpha-2 country code. |
**language** | **string** | ISO 639-1 language code. |
**network** | [**\FlowHunt\Model\PlannerNetwork**](PlannerNetwork.md) |  | [optional]
**refresh** | **bool** | Bypass the cached answer and ask Google again. | [optional] [default to false]
**queries** | **string[]** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
