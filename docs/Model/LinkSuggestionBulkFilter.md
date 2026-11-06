# # LinkSuggestionBulkFilter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter** | **string[]** | Up to 20 &#x60;field:operator:value&#x60; conditions, e.g. &#x60;page:contains:/blog/&#x60;. Different fields AND, and so do repeats of one field, except &#x60;is&#x60;, which ORs: repeat &#x60;page:is:&lt;url&gt;&#x60; to read a list of URLs. A field&#39;s repeated &#x60;is&#x60; values count as one condition, up to 500 values in all. &#x60;gte&#x60;/&#x60;lte&#x60; take a number, or a YYYY-MM-DD date on a date field. Fields on this report: anchor_text (contains, is, is_not, not_contains); applied_at (gte, is, is_not, lte); destination_url (contains, is, is_not, not_contains); keyword (contains, is, is_not, not_contains); occurrences (gte, lte); source_url (contains, is, is_not, not_contains); status (is, is_not). | [optional]
**rule_id** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
