# # AmICitedEshopCustomerIdentity

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_key** | **string** |  |
**segment** | **string** | Empty when the segment mart has not seen this customer yet -- a customer imported since the last whole-table refresh has orders but no standing. |
**recency_days** | **int** |  |
**frequency** | **int** |  |
**monetary_micros** | **int** |  |
**contribution_micros** | **int** |  |
**first_order_date** | **\DateTime** |  |
**last_order_date** | **\DateTime** |  |
**first_product_key** | **string** |  |
**email** | **string** | The mask for an anonymised shop, empty for an order imported before the shop was asked -- three states, not two. | [optional] [default to '']
**name** | **string** | What to title a page with: a company&#39;s own name, or a person&#39;s parts joined. | [optional] [default to '']
**first_name** | **string** |  | [optional] [default to '']
**last_name** | **string** |  | [optional] [default to '']
**aov_micros** | **float** |  |
**contribution_margin** | **float** |  |
**lifespan_days** | **int** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
