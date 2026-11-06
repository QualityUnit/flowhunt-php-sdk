# # AmICitedEshopSegmentMatrixResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cells** | [**\FlowHunt\Model\AmICitedEshopSegmentMatrixCell[]**](AmICitedEshopSegmentMatrixCell.md) |  |
**currency_code** | **string** |  |
**segment_by** | **string** | The row axis -- the same value the &#x60;segment_by&#x60; query parameter accepts, echoed back rather than assumed by the page. |
**split_by** | **string** | The column axis crossed against &#x60;segment_by&#x60;. |
**row_axis_title** | **string** | &#x60;segment_by&#x60;&#39;s short name, for the header. |
**row_axis_question** | **string** | The question &#x60;segment_by&#x60; answers. |
**col_axis_title** | **string** | &#x60;split_by&#x60;&#39;s short name, for the header. |
**col_axis_question** | **string** | The question &#x60;split_by&#x60; answers. |
**row_axis_folded** | **bool** | True when &#x60;segment_by&#x60; held more than the 12 largest buckets by revenue and the remainder was folded into an &#x60;other&#x60; row on this axis. A folded &#x60;other&#x60; bucket is not drillable to a customer list, the same as the single-axis dynamic cap. |
**col_axis_folded** | **bool** | The same folding flag as &#x60;row_axis_folded&#x60;, for &#x60;split_by&#x60;. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
