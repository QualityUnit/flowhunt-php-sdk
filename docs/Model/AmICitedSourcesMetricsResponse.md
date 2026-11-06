# # AmICitedSourcesMetricsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  |
**domain_id** | **string** |  |
**domain_name** | **string** |  |
**brand_name** | **string** |  | [optional]
**range** | [**\FlowHunt\Model\AmICitedMetricsRange**](AmICitedMetricsRange.md) |  |
**stats** | [**\FlowHunt\Model\AmICitedSourcesStats**](AmICitedSourcesStats.md) |  |
**providers** | [**\FlowHunt\Model\AmICitedSeriesMeta[]**](AmICitedSeriesMeta.md) |  |
**dates** | **\DateTime[]** |  |
**provider_series** | [**\FlowHunt\Model\AmICitedSourceProviderSeries[]**](AmICitedSourceProviderSeries.md) |  |
**domain_series** | [**\FlowHunt\Model\AmICitedSourceDomainSeries[]**](AmICitedSourceDomainSeries.md) |  |
**url_series** | [**\FlowHunt\Model\AmICitedSourceUrlSeries[]**](AmICitedSourceUrlSeries.md) |  |
**domains** | [**\FlowHunt\Model\AmICitedSourceDomainRow[]**](AmICitedSourceDomainRow.md) |  |
**urls** | [**\FlowHunt\Model\AmICitedSourceUrlRow[]**](AmICitedSourceUrlRow.md) |  |
**mix** | **array<string,array<string,int[]>>** |  | [optional]
**weekly_cadence** | **bool** |  | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
