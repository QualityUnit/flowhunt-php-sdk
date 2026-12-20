# # LinkOfferEvaluationResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **string** |  |
**source_summary** | **string** |  | [optional]
**source_metrics** | [**\FlowHunt\Model\BacklinkSourceMetricsSummarySchema**](BacklinkSourceMetricsSummarySchema.md) |  | [optional]
**source_metrics_state** | [**\FlowHunt\Model\SourceMetricsState**](SourceMetricsState.md) |  |
**source_strength** | **float** | 0 weak to 1 strong |
**suggestions** | [**\FlowHunt\Model\AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema[]**](AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema.md) |  |
**source_page** | [**\FlowHunt\Model\LinkSiteSummarySchema**](LinkSiteSummarySchema.md) |  | [optional]
**source_domain** | [**\FlowHunt\Model\LinkSiteSummarySchema**](LinkSiteSummarySchema.md) |  | [optional]
**insights_state** | [**\FlowHunt\Model\SourceMetricsState**](SourceMetricsState.md) | State of the paid report: page and site summaries, content match | [optional]
**content_read** | **bool** | The offered page&#39;s text is embedded | [optional] [default to false]
**content_complete** | **bool** | The offered page and every covered priority page are embedded | [optional] [default to false]
**content_matches** | [**\FlowHunt\Model\LinkContentMatchSchema[]**](LinkContentMatchSchema.md) |  | [optional]
**source_labels** | [**\FlowHunt\Model\LinkPageLabelsSchema**](LinkPageLabelsSchema.md) |  | [optional]
**ai_citations** | [**\FlowHunt\Model\LinkAiCitationsSchema**](LinkAiCitationsSchema.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
