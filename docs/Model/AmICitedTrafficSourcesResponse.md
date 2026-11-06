# # AmICitedTrafficSourcesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sources** | [**\FlowHunt\Model\AppPresentationSchemasResponsesAmicitedTrafficSourcesAmICitedTrafficSourceSeries[]**](AppPresentationSchemasResponsesAmicitedTrafficSourcesAmICitedTrafficSourceSeries.md) |  |
**countries** | [**\FlowHunt\Model\AmICitedTrafficSegmentRow[]**](AmICitedTrafficSegmentRow.md) | The busiest countries, organic only: the ad campaign mart carries no country, so a paid source cannot appear here. |
**devices** | [**\FlowHunt\Model\AmICitedTrafficSegmentRow[]**](AmICitedTrafficSegmentRow.md) | The same, by device class. |
**page_types** | [**\FlowHunt\Model\AmICitedTrafficPageTypeRow[]**](AmICitedTrafficPageTypeRow.md) | Which kind of page each source sent traffic to. Organic only and at the page grain: a label belongs to a URL, and neither the site rows nor the ad campaign rows carry one. |
**channels** | [**\FlowHunt\Model\AmICitedTrafficChannelRow[]**](AmICitedTrafficChannelRow.md) | What GA4 classified the site&#39;s sessions as, which is the half the warehouse cannot see: direct, referral, social, email and AI assistants. Sessions, not clicks, and empty without a GA4 connection. |
**paid_excluded_by_segment** | **bool** | True when a country or device narrowed the read, which drops every ad platform from &#x60;sources&#x60; because the ad mart carries neither column. |
**prior_clicks** | **int** |  | [optional]
**prior_impressions** | **int** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
