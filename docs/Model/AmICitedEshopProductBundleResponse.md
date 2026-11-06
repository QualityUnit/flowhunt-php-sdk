# # AmICitedEshopProductBundleResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sizes** | [**\FlowHunt\Model\AmICitedEshopBasketSizeBand[]**](AmICitedEshopBasketSizeBand.md) |  |
**comparison_sizes** | [**\FlowHunt\Model\AmICitedEshopBasketSizeBand[]**](AmICitedEshopBasketSizeBand.md) | The same distribution over the baseline window, empty when the reader turned comparison off. Only the sizes are read twice: the other four statements self-join the order lines, and a baseline nobody asked to rank would double the page&#39;s cost for one chart. | [optional]
**itemsets** | [**\FlowHunt\Model\AmICitedEshopProductItemset[]**](AmICitedEshopProductItemset.md) | Every qualifying combination, strongest lift first. |
**substitutes** | [**\FlowHunt\Model\AmICitedEshopProductItemset[]**](AmICitedEshopProductItemset.md) | Sets bought together less often than chance: alternatives rather than bundles, which should not be merchandised side by side. |
**untapped** | [**\FlowHunt\Model\AmICitedEshopProductItemset[]**](AmICitedEshopProductItemset.md) | Strong pairings hardly any basket holds yet. |
**anchors** | [**\FlowHunt\Model\AmICitedEshopAnchorProduct[]**](AmICitedEshopAnchorProduct.md) |  |
**product_names** | **array<string,string>** | Product name by key, so a set can be labelled without a second read. Falls back to the key where the shop reported no name. |
**total_baskets** | **int** | Realized orders holding at least one identified product. Cancelled and unrealized orders are not baskets: a cancelled order holding two products is not evidence they are bought together. |
**min_baskets** | **int** | Baskets a set had to reach to appear here. Rendered rather than implied, because a reader who does not know the floor cannot tell a missing pairing from a filtered one. |
**strongest_pairing_baskets** | **int** |  | [optional]
**itemsets_truncated** | **bool** | True when the cap bound. The sets dropped are the least-supported ones that still qualified. |
**currency_code** | **string** |  |
**itemset_limit** | **int** | How many sets each pass was capped at, so a truncated list is never mistaken for the whole. |
**untapped_min_lift** | **float** | Shown in the UI, so the untapped and substitute bars are stated rather than implied. |
**untapped_max_support** | **float** |  |
**substitute_max_lift** | **float** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
