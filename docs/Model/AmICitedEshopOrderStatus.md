# # AmICitedEshopOrderStatus

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_status_raw** | **string** |  |
**classification** | **string** | realized, cancelled, not_realized (mapped and uncancelled, but the payment/state matrix still counts no revenue -- a rejected payment is the case that named this), mixed (this status earns on some orders and not others, because realization also depends on the payment kind), or unclassified when the operator has not mapped this status yet. Never realized by default. |
**orders** | **int** |  |
**revenue_net_micros** | **int** |  |
**realized_orders** | **int** |  |
**realized_revenue_micros** | **int** |  |
**orders_share** | **float** |  |
**revenue_share** | **float** |  |
**average_age_days** | **float** |  | [optional]
**is_open** | **bool** | Whether orders in this status are still waiting on the shop: uncancelled and pending or paid. Fulfilled, completed, cancelled and unmapped statuses are not open. |
**stuck_orders** | **int** | Orders placed in the window more than &#x60;stuck_after_days&#x60; days before its end and still in this open status. Always 0 on a status that is not open, and on a window shorter than the threshold. An order placed before the window starts is not counted. |
**stuck_revenue_micros** | **int** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
