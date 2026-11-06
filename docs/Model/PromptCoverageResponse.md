# # PromptCoverageResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**owner** | [**\FlowHunt\Model\PromptOwnerResponse**](PromptOwnerResponse.md) |  |
**coverage** | [**\FlowHunt\Model\PromptCoverageEntryResponse[]**](PromptCoverageEntryResponse.md) |  | [optional]
**gaps** | [**\FlowHunt\Model\PromptCoverageEntryResponse[]**](PromptCoverageEntryResponse.md) |  | [optional]
**new_page_candidates** | [**\FlowHunt\Model\NewPageCandidateResponse[]**](NewPageCandidateResponse.md) |  | [optional]
**thresholds** | [**\FlowHunt\Model\CoverageThresholdsResponse**](CoverageThresholdsResponse.md) |  |
**transform_version** | **string** |  |
**computed_at** | **string** |  | [optional]
**is_stale** | **bool** |  | [optional] [default to true]
**owner_candidates** | [**\FlowHunt\Model\PromptOwnerCandidateResponse[]**](PromptOwnerCandidateResponse.md) |  | [optional]
**owner_candidate_comparison** | [**\FlowHunt\Model\PromptOwnerCandidateComparisonResponse**](PromptOwnerCandidateComparisonResponse.md) |  | [optional]
**owner_candidate_context** | [**\FlowHunt\Model\PromptOwnerCandidateContextResponse**](PromptOwnerCandidateContextResponse.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
