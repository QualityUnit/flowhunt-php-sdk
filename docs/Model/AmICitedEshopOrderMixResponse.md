# # AmICitedEshopOrderMixResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**statuses** | [**\FlowHunt\Model\AmICitedEshopOrderStatus[]**](AmICitedEshopOrderStatus.md) |  |
**comparison_statuses** | [**\FlowHunt\Model\AmICitedEshopOrderStatus[]**](AmICitedEshopOrderStatus.md) | The same status table over the baseline window, empty when the reader turned comparison off. Match rows on &#x60;order_status_raw&#x60;; a status missing here is new in this window. | [optional]
**buyer_types** | [**\FlowHunt\Model\AmICitedEshopBuyerType[]**](AmICitedEshopBuyerType.md) |  |
**sequence** | [**\FlowHunt\Model\AmICitedEshopOrderSequence[]**](AmICitedEshopOrderSequence.md) |  |
**expense_source_by_month** | [**\FlowHunt\Model\AmICitedEshopExpenseSourceMonth[]**](AmICitedEshopExpenseSourceMonth.md) |  |
**covered_micros** | **int** |  |
**assumed_micros** | **int** |  |
**covered_share** | **float** |  |
**payment_methods** | [**\FlowHunt\Model\AmICitedEshopPaymentMethod[]**](AmICitedEshopPaymentMethod.md) |  |
**currencies** | [**\FlowHunt\Model\AmICitedEshopCurrency[]**](AmICitedEshopCurrency.md) |  |
**carriers** | [**\FlowHunt\Model\AmICitedEshopCarrier[]**](AmICitedEshopCarrier.md) |  |
**refund_proxy_by_month** | [**\FlowHunt\Model\AmICitedEshopRefundProxyMonth[]**](AmICitedEshopRefundProxyMonth.md) |  |
**currency_code** | **string** |  |
**min_orders_for_confidence** | **int** | Shown in the UI, so the B2B/B2C confidence guardrail is stated rather than implied. |
**stuck_after_days** | **int** | How many days an open order waits before it counts as stuck, measured to the end of the window. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
