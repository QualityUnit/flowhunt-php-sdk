# # AmICitedEshopLtvCut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dimension** | **string** | country, channel, acquisition_source, buyer_type, first_order_size, first_product, first_category or first_brand — how the customer arrived, never how they were valued. acquisition_source is the first order&#39;s campaign source (UTM); not_recorded when the order carries none. |
**value** | **string** |  |
**customers** | **int** |  |
**ltv_micros** | **float** |  |
**contribution_per_customer_micros** | **float** |  |
**orders_per_customer** | **float** |  |
**has_enough_data** | **bool** | False below the shared observation floor: a figure behind a handful of customers is an anecdote. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
