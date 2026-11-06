# # AmICitedEshopCostInputsUpsertRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effective_from** | **\DateTime** |  |
**effective_to** | **\DateTime** |  | [optional]
**packaging_cost_per_order_micros** | **int** |  |
**shipping_net_per_order_micros** | **int** | Signed, and negative for most shops: delivery charged rarely covers what the carrier bills, and the gap is a real cost per order. |
**shipping_net_per_order_by_country** | **array<string,int>** |  | [optional]
**fixed_monthly_overhead_micros** | **int** | Monthly, not daily. The mart allocates it across the month&#39;s real day count so a 28-day and a 31-day month stay comparable. |
**payment_fee_pct** | [**\FlowHunt\Model\PaymentFeePct**](PaymentFeePct.md) |  |
**missing_cost_margin_pct** | [**\FlowHunt\Model\MissingCostMarginPct**](MissingCostMarginPct.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
