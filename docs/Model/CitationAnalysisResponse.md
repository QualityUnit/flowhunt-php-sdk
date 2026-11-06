# # CitationAnalysisResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt** | [**\FlowHunt\Model\PromptRefSchema**](PromptRefSchema.md) |  |
**n_sources** | **int** |  |
**n_skipped** | **int** |  |
**sources** | [**\FlowHunt\Model\SourceRefSchema[]**](SourceRefSchema.md) |  | [optional]
**domain_citations** | **array<string,int>** |  | [optional]
**domain_avg_position** | **array<string,float>** |  | [optional]
**domain_web_vitals** | [**array<string,\FlowHunt\Model\AmICitedSourceWebVitals>**](AmICitedSourceWebVitals.md) |  | [optional]
**prompt_coverage** | [**\FlowHunt\Model\CoverageRowSchema**](CoverageRowSchema.md) |  | [optional]
**coverage** | [**\FlowHunt\Model\CoverageRowSchema[]**](CoverageRowSchema.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
