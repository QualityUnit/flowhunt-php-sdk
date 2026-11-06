# # AmICitedEshopAssortmentResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pareto** | [**\FlowHunt\Model\AmICitedEshopProductContribution[]**](AmICitedEshopProductContribution.md) | Every product that sold in the window, ranked by revenue with ties broken by product key. |
**pareto_ranked_by** | [**\FlowHunt\Model\ParetoBasis**](ParetoBasis.md) | Revenue, the measured basis used by the monotonic ABC curve. |
**catalogue_product_count** | **int** | Every product the Pareto lists plus the products the Products report lists that did not sell in the window, counted once by product key. Never below the length of &#x60;pareto&#x60;. |
**pairs** | [**\FlowHunt\Model\AmICitedEshopAttachRatePair[]**](AmICitedEshopAttachRatePair.md) |  |
**trends** | [**\FlowHunt\Model\AppPresentationSchemasResponsesAmicitedEshopAssortmentAmICitedEshopProductTrend[]**](AppPresentationSchemasResponsesAmicitedEshopAssortmentAmICitedEshopProductTrend.md) |  |
**currency_code** | **string** |  |
**attach_rate_pair_limit** | **int** | How many pairs &#x60;pairs&#x60; was capped at, so a truncated list is never mistaken for the whole. |
**rising_growth_threshold** | **float** | Shown in the UI, so the rising/falling split is stated rather than implied. |
**falling_growth_threshold** | **float** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
