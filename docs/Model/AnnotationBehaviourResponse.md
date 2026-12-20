# # AnnotationBehaviourResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected** | **bool** | Whether Microsoft Clarity is connected |
**event_date** | **\DateTime** |  |
**scope_type** | **string** |  |
**scope_value** | **string** |  |
**baseline_start** | **\DateTime** |  |
**baseline_end** | **\DateTime** |  |
**post_start** | **\DateTime** |  | [optional]
**post_end** | **\DateTime** |  | [optional]
**baseline_days_stored** | **int** | Days with Clarity data before the change | [optional] [default to 0]
**post_days_stored** | **int** | Days with Clarity data since the change | [optional] [default to 0]
**metrics** | [**\FlowHunt\Model\AnnotationBehaviourMetricResponse[]**](AnnotationBehaviourMetricResponse.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
