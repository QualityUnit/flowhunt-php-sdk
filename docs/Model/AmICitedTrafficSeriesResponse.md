# # AmICitedTrafficSeriesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keywords** | [**\FlowHunt\Model\AmICitedTrafficSeriesPoint[]**](AmICitedTrafficSeriesPoint.md) | Distinct keywords that ranked that day. |
**striking_distance** | [**\FlowHunt\Model\AmICitedTrafficSeriesPoint[]**](AmICitedTrafficSeriesPoint.md) | Keywords inside the striking-distance band, counted with the same bounds the report itself uses. |
**top_3** | [**\FlowHunt\Model\AmICitedTrafficSeriesPoint[]**](AmICitedTrafficSeriesPoint.md) | Keywords ranking at position 3 or better. Cumulative, so a keyword at 2 is counted here and in every wider band -- disjoint bands would dip when a keyword improved out of one into the next. |
**top_10** | [**\FlowHunt\Model\AmICitedTrafficSeriesPoint[]**](AmICitedTrafficSeriesPoint.md) |  |
**top_20** | [**\FlowHunt\Model\AmICitedTrafficSeriesPoint[]**](AmICitedTrafficSeriesPoint.md) |  |
**top_100** | [**\FlowHunt\Model\AmICitedTrafficSeriesPoint[]**](AmICitedTrafficSeriesPoint.md) |  |
**clicks** | [**\FlowHunt\Model\AmICitedTrafficSeriesPoint[]**](AmICitedTrafficSeriesPoint.md) |  |
**impressions** | [**\FlowHunt\Model\AmICitedTrafficSeriesPoint[]**](AmICitedTrafficSeriesPoint.md) |  |
**ai_search_impressions** | [**\FlowHunt\Model\AmICitedTrafficSeriesPoint[]**](AmICitedTrafficSeriesPoint.md) | Impressions of the searches carrying a &#x60;site:&#x60; operator, which is how an assistant&#39;s fan-out reaches Search Console. The AI searches card&#39;s own figure: impressions rather than a keyword count, because a model reads those results instead of clicking them. Empty on a page-scoped read, which cannot answer it. |
**pages** | [**\FlowHunt\Model\AmICitedTrafficSeriesPoint[]**](AmICitedTrafficSeriesPoint.md) | Distinct pages that ranked that day. The mart holds a page because an engine showed it, so this is the pages that took impressions. |
**click_pages** | [**\FlowHunt\Model\AmICitedTrafficSeriesPoint[]**](AmICitedTrafficSeriesPoint.md) | Distinct pages that took at least one organic click that day. The subset of &#x60;pages&#x60; a reader means by traffic, and much the smaller of the two. |
**directories** | [**\FlowHunt\Model\AmICitedTrafficSeriesPoint[]**](AmICitedTrafficSeriesPoint.md) | Distinct directories that ranked that day. Organic only: a directory is derived from the page on the organic write path and no paid row carries one. |
**paid_pages** | [**\FlowHunt\Model\AmICitedTrafficSeriesPoint[]**](AmICitedTrafficSeriesPoint.md) | Distinct pages the ads platforms served an impression for that day. |
**paid_click_pages** | [**\FlowHunt\Model\AmICitedTrafficSeriesPoint[]**](AmICitedTrafficSeriesPoint.md) | Distinct pages that took at least one paid click that day, the paid counterpart of &#x60;click_pages&#x60;. |
**paid_keywords** | [**\FlowHunt\Model\AmICitedTrafficSeriesPoint[]**](AmICitedTrafficSeriesPoint.md) |  |
**paid_clicks** | [**\FlowHunt\Model\AmICitedTrafficSeriesPoint[]**](AmICitedTrafficSeriesPoint.md) |  |
**sources** | [**\FlowHunt\Model\AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries[]**](AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries.md) | What each connected source reported, figure by figure, so the report directory can give every one of a source&#39;s cards the figure its own report is about. A keyword the site both ranks for and bids on counts once per source, which is what the question means. |
**scopes** | [**\FlowHunt\Model\AmICitedTrafficScopeSeries[]**](AmICitedTrafficScopeSeries.md) | One entry per URL in &#x60;scope_values&#x60;, in the order asked; the figures above are empty on such a read. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
