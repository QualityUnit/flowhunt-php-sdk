# # AmICitedPromptBulkCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** | AmICited domain ID |
**contents** | **string[]** | Prompt texts |
**tag_id** | **string** |  | [optional]
**schedule** | [**\FlowHunt\Model\AmICitedPromptSchedule**](AmICitedPromptSchedule.md) |  | [optional]
**semantic_map_enabled** | **bool** |  | [optional] [default to false]
**priority** | **bool** | Use DataForSEO&#39;s high-priority queue (results in ~5 min instead of ~45, billed double per result page). Newly created prompts on active domains are dispatched immediately; omit this for the standard provider queue. | [optional] [default to false]
**country** | **string** | ISO alpha-2 tracking country | [optional] [default to 'US']
**providers** | **string[]** |  | [optional]
**update_duplicates** | **bool** | Also apply schedule, providers, tag and semantic map to prompts that already exist with the same text and country. | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
