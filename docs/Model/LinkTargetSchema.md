# # LinkTargetSchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_id** | **string** |  |
**domain_id** | **string** |  |
**url** | **string** |  |
**priority** | [**\FlowHunt\Model\LinkTargetPriority**](LinkTargetPriority.md) |  |
**target_links** | **int** |  |
**max_new_links_per_month** | **int** |  |
**note** | **string** |  | [optional]
**live_links** | **int** | Active monitored backlinks to the page |
**pending_links** | **int** | Agreed links not yet confirmed live |
**recent_links** | **int** | Live or agreed links dated within the pacing window |
**created_at** | **string** |  |
**updated_at** | **string** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
