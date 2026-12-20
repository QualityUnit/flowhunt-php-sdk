# # AmICitedLocalResultsSubmitRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** | The tracked domain every result in this batch belongs to. |
**collector** | [**\FlowHunt\Model\LocalResultCollector**](LocalResultCollector.md) | What collected the answers. Only &#x60;desktop&#x60; is accepted. | [optional]
**results** | [**\FlowHunt\Model\LocalResultItem[]**](LocalResultItem.md) | The checked answers, at most 100 per call. One result is kept per prompt, engine, country and UTC day; sending the same day again updates it. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
