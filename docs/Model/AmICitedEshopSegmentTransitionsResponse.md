# # AmICitedEshopSegmentTransitionsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transitions** | [**\FlowHunt\Model\AmICitedEshopSegmentTransition[]**](AmICitedEshopSegmentTransition.md) |  |
**order_transition_times** | [**\FlowHunt\Model\AmICitedEshopOrderTransitionTime[]**](AmICitedEshopOrderTransitionTime.md) | Observed pairs only. No row means nobody made that transition. |
**currency_code** | **string** |  |
**as_of_before** | **string** | The comparison date every customer&#39;s earlier bucket was recomputed as of. |
**as_of_after** | **string** | The current date every customer&#39;s later bucket was recomputed as of. |
**buckets** | **string[]** | Every bucket appearing on either side, in this axis&#39;s own display order, so both edges of the grid can be laid out before the cells are placed. |
**acquired** | **int** | Customers who had not ordered at all as of the comparison date. |
**moved** | **int** | Customers who now hold a different bucket. |
**held** | **int** | Customers still in the bucket they were in. |
**before_recency_threshold_days** | **int** |  | [optional]
**after_recency_threshold_days** | **int** |  | [optional]
**segment_by** | **string** | The axis these labels were cut on, echoed back rather than assumed by the page. |
**axis_title** | **string** | This axis&#39;s short name, for the page header. |
**axis_question** | **string** | The question this axis answers, sourced from the axis&#39;s own registry rather than duplicated here as a string literal. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
