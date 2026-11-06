# # SiteAuditAnchorTextsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  |
**scan_date** | **\DateTime** |  |
**links** | **int** |  |
**distinct_anchors** | **int** |  |
**diversity** | **float** |  | [optional]
**empty_anchors** | **int** |  |
**generic_anchors** | **int** |  |
**naked_url_anchors** | **int** |  |
**terms** | [**\FlowHunt\Model\SiteAuditAnchorTermSchema[]**](SiteAuditAnchorTermSchema.md) |  |
**themes** | [**\FlowHunt\Model\SiteAuditAnchorThemeSchema[]**](SiteAuditAnchorThemeSchema.md) |  |
**targets** | [**\FlowHunt\Model\SiteAuditAnchorTargetSchema[]**](SiteAuditAnchorTargetSchema.md) |  |
**attributes** | [**\FlowHunt\Model\SiteAuditLinkAttributeSchema[]**](SiteAuditLinkAttributeSchema.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
