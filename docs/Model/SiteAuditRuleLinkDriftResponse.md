# # SiteAuditRuleLinkDriftResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  |
**rule_id** | **string** |  | [optional]
**authored_only** | **bool** |  |
**average_drift_from_destination** | **float** |  | [optional]
**links_with_destination_drift** | **int** |  |
**average_drift_from_keyword** | **float** |  | [optional]
**links_with_keyword_drift** | **int** |  |
**unmeasured_links** | **int** |  |
**bands** | [**\FlowHunt\Model\SiteAuditRuleLinkDriftBandSchema[]**](SiteAuditRuleLinkDriftBandSchema.md) |  |
**traffic_buckets** | **string[]** |  |
**traffic_by_drift** | [**\FlowHunt\Model\SiteAuditRuleLinkTrafficCellSchema[]**](SiteAuditRuleLinkTrafficCellSchema.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
