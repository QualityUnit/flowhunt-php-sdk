# # SiteAuditQuoteRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**requests_per_second** | **float** | How many page fetches per second the scan sends to the site. | [optional] [default to 2.0]
**concurrency** | **int** | How many fetches may be in flight at once. | [optional] [default to 2]
**max_urls** | **int** | Stop after this many URLs; the plan may lower it further. | [optional] [default to 10000]
**max_duration_minutes** | **int** | Stop after this long, whatever is left. | [optional] [default to 720]
**request_timeout_seconds** | **int** | Give up on one page after this long and count it failed. | [optional] [default to 20]
**stop_error_rate** | **float** | Stop when this share of recent fetches fail (timeouts, 5xx), so a site that is down is not charged for. | [optional] [default to 0.5]
**include_external_links** | **bool** | Store links pointing to other sites as well. | [optional] [default to true]
**include_url_patterns** | **string[]** | Regular expressions; when given, only URLs matching one are scanned. | [optional]
**exclude_url_patterns** | **string[]** | Regular expressions; a URL matching any of them is skipped. | [optional]
**repeat_every_days** | **int** |  | [optional]
**scheduled_for** | **\DateTime** |  | [optional]
**run_now_source_id** | **string** |  | [optional]
**sitemap_discovery_id** | **string** |  | [optional]
**sitemap_urls** | **string[]** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
