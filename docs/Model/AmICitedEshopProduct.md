# # AmICitedEshopProduct

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **string** |  |
**sku** | **string** |  |
**product_name** | **string** |  |
**orders** | **int** |  |
**units** | **float** |  |
**revenue_net_micros** | **int** |  |
**product_cost_micros** | **int** |  |
**contribution_micros** | **int** |  |
**missing_revenue_micros** | **int** | Revenue from sales that have no purchase price. It is left out of the cost and the contribution. |
**margin** | **float** |  |
**revenue_per_unit_micros** | **float** |  |
**cost_basis** | **string** | measured: every line carries a mapped purchase cost or a platform cost. estimated: some lines use your assumed margin or have no cost, so the figures are partly an assumption. missing: no line has a cost, so cost, contribution and margin are not reported. |
**list_price_micros** | **int** |  |
**regular_price_micros** | **int** |  |
**sale_price_micros** | **int** |  |
**sale_starts_at** | **\DateTime** |  |
**sale_ends_at** | **\DateTime** |  |
**markdown** | **float** |  |
**purchase_cost_micros** | **int** |  |
**stock_value_cost_micros** | **int** |  |
**stock_quantity** | **float** |  |
**on_hand_quantity** | **float** |  |
**available_quantity** | **float** |  |
**inventory_location_count** | **int** |  |
**is_listed** | **bool** | Whether a current catalogue entry could be matched to this. |
**is_variant** | **bool** | Whether this is a size of a listed product rather than a listing of its own. It carries the product&#39;s page but not its stock or list price, which describe the listing and cover every size. |
**sold_nothing** | **bool** |  |
**margin_over_list** | **float** |  |
**product_url** | **string** | The product&#39;s page on the shop; empty when it has none. |
**category_path** | **string** | The whole catalogue path, &#39; &gt; &#39;-separated; empty when the product is shelved nowhere or no listing matched it. |
**brand** | **string** | Empty when the catalogue records none. |
**trend** | [**\FlowHunt\Model\AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend**](AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
