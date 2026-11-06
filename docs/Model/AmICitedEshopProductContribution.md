# # AmICitedEshopProductContribution

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **string** |  |
**sku** | **string** |  |
**product_name** | **string** |  |
**revenue_net_micros** | **int** |  |
**product_cost_micros** | **int** |  |
**contribution_micros** | **int** |  |
**missing_revenue_micros** | **int** | Revenue from sales that have no purchase price. It is left out of the cost and the contribution. |
**cost_basis** | **string** | measured: every line carries a mapped purchase cost or a platform cost. estimated: some lines use your assumed margin or have no cost, so the figures are partly an assumption. missing: no line has a cost, so cost and contribution are not reported. |
**revenue_share** | **float** |  |
**cumulative_revenue_share** | **float** |  |
**abc_class** | [**\FlowHunt\Model\AbcClass**](AbcClass.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
