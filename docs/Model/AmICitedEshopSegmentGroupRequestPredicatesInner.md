# # AmICitedEshopSegmentGroupRequestPredicatesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**combinator** | [**\FlowHunt\Model\SegmentRuleCombinator**](SegmentRuleCombinator.md) |  | [optional]
**predicates** | [**\FlowHunt\Model\AmICitedEshopSegmentGroupRequestPredicatesInner[]**](AmICitedEshopSegmentGroupRequestPredicatesInner.md) | At least one condition: an empty group would select the entire customer base under a name that promises otherwise. |
**field** | **string** | A column of the customer segment mart. Validated against the mart&#39;s own column list -- anything else is rejected, never ignored, because a dropped condition silently widens the segment. |
**operator** | [**\FlowHunt\Model\SegmentRuleOperator**](SegmentRuleOperator.md) |  |
**value** | [**\FlowHunt\Model\Value1**](Value1.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
