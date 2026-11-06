# # SiteAuditInternalLinksResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  |
**scan_date** | **\DateTime** |  |
**traffic_since** | **\DateTime** |  |
**traffic_until** | **\DateTime** |  |
**pages** | **int** |  |
**internal_links** | **int** |  |
**internal_links_body** | **int** |  | [optional] [default to 0]
**linked_pages** | **int** |  |
**avg_outbound_internal** | **float** |  |
**avg_outbound_internal_body** | **float** |  | [optional] [default to 0.0]
**median_outbound_internal** | **int** |  | [optional]
**orphan_pages** | **int** |  |
**pages_without_outbound** | **int** |  |
**median_click_depth** | **int** |  | [optional]
**max_click_depth** | **int** |  | [optional]
**broken_internal_links** | **int** |  |
**equity_bands** | [**\FlowHunt\Model\SiteAuditEquityBandSchema[]**](SiteAuditEquityBandSchema.md) |  |
**equity_gini** | **float** |  | [optional]
**equity_top_decile_share** | **float** |  | [optional]
**depth_bands** | [**\FlowHunt\Model\SiteAuditDepthBandSchema[]**](SiteAuditDepthBandSchema.md) |  |
**correlations** | [**\FlowHunt\Model\SiteAuditCorrelationSchema[]**](SiteAuditCorrelationSchema.md) |  |
**opportunities** | [**\FlowHunt\Model\SiteAuditLinkOpportunitySchema[]**](SiteAuditLinkOpportunitySchema.md) |  |
**points** | [**\FlowHunt\Model\SiteAuditLinkPointSchema[]**](SiteAuditLinkPointSchema.md) |  |
**placements** | [**\FlowHunt\Model\SiteAuditPlacementCountSchema[]**](SiteAuditPlacementCountSchema.md) |  |
**drift_performance** | [**\FlowHunt\Model\SiteAuditLinkDriftPerformanceSchema**](SiteAuditLinkDriftPerformanceSchema.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
