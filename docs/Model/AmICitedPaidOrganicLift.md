# # AmICitedPaidOrganicLift

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**available** | **bool** |  |
**unavailable_reason** | **string** |  |
**minimum_days** | **int** |  |
**verdict_available** | **bool** |  |
**verdict_reason** | **string** |  |
**strongest_lag_days** | **int** |  |
**strongest_correlation** | **float** |  |
**association_only** | **bool** | Always true: correlations are associations, never causal claims. |
**confounders** | **string[]** |  |
**series** | [**\FlowHunt\Model\AmICitedOrganicLiftDay[]**](AmICitedOrganicLiftDay.md) |  |
**lags** | [**\FlowHunt\Model\AmICitedLagAssociation[]**](AmICitedLagAssociation.md) |  |
**channel_associations** | [**\FlowHunt\Model\AmICitedChannelLiftAssociation[]**](AmICitedChannelLiftAssociation.md) | Per paid channel, its daily paid clicks against organic clicks. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
