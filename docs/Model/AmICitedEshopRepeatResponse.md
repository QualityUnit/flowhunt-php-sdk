# # AmICitedEshopRepeatResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_frequency** | [**\FlowHunt\Model\AmICitedOrderFrequencyBucket[]**](AmICitedOrderFrequencyBucket.md) |  |
**gap_distribution** | [**\FlowHunt\Model\AmICitedGapBucket[]**](AmICitedGapBucket.md) |  |
**transitions** | [**\FlowHunt\Model\AmICitedTransitionTiming[]**](AmICitedTransitionTiming.md) |  |
**follow_up_orders** | **int** | Orders placed the same or the next calendar day after the customer&#39;s previous order. Left out of the gaps and transitions unless follow-ups were asked for, and the orders after them renumbered, so a customer&#39;s first real repeat is always their 1 -&gt; 2 transition. |
**comparison_transitions** | [**\FlowHunt\Model\AmICitedTransitionTiming[]**](AmICitedTransitionTiming.md) | The same transitions over the comparison window. Empty when no comparison window was supplied. |
**trailing_year_transitions** | [**\FlowHunt\Model\AmICitedTransitionTiming[]**](AmICitedTransitionTiming.md) | The same transitions over the 365 days ending on the window&#39;s last day, counting only gaps no longer than the window, since the window cannot see a longer one. Empty when the window spans a year or more, which already holds the trailing year. |
**time_to_nth** | [**\FlowHunt\Model\AmICitedTimeToNth[]**](AmICitedTimeToNth.md) |  |
**value_by_sequence** | [**\FlowHunt\Model\AmICitedValueBySequence[]**](AmICitedValueBySequence.md) |  |
**order_size_mix** | [**\FlowHunt\Model\AmICitedOrderSizeBucket[]**](AmICitedOrderSizeBucket.md) |  |
**concentration** | [**\FlowHunt\Model\AmICitedConcentrationPoint[]**](AmICitedConcentrationPoint.md) |  |
**monthly_revenue_split** | [**\FlowHunt\Model\AmICitedMonthlyRevenueSplit[]**](AmICitedMonthlyRevenueSplit.md) |  |
**weekly_returning_share** | [**\FlowHunt\Model\AmICitedWeeklyReturningShare[]**](AmICitedWeeklyReturningShare.md) |  |
**currency_code** | **string** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
