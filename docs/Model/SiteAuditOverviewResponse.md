# # SiteAuditOverviewResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run** | [**\FlowHunt\Model\SiteAuditRunSchema**](SiteAuditRunSchema.md) |  |
**pages_total** | **int** |  |
**pages_html** | **int** |  |
**pages_indexable** | **int** |  |
**status_buckets** | **array<string,int>** |  |
**pages_with_errors** | **int** |  |
**pages_with_warnings** | **int** |  |
**issue_counts** | [**\FlowHunt\Model\SiteAuditIssueCountSchema[]**](SiteAuditIssueCountSchema.md) |  |
**internal_edges** | **int** |  |
**external_edges** | **int** |  |
**external_domains** | **int** |  |
**avg_outbound_internal** | **float** |  |
**orphan_pages** | **int** |  |
**max_click_depth** | **int** |  | [optional]
**depth_histogram** | **array<string,int>** |  |
**hreflang_pages** | **int** |  |
**hreflang_missing_return_pages** | **int** |  |
**avg_response_ms** | **float** |  | [optional]
**median_word_count** | **int** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
