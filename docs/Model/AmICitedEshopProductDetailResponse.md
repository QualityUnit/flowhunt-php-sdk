# # AmICitedEshopProductDetailResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**identity** | [**\FlowHunt\Model\AmICitedEshopProductIdentity**](AmICitedEshopProductIdentity.md) |  |
**days** | [**\FlowHunt\Model\AmICitedEshopProductDay[]**](AmICitedEshopProductDay.md) |  |
**cost_periods** | [**\FlowHunt\Model\AmICitedEshopCostPeriod[]**](AmICitedEshopCostPeriod.md) |  |
**currency_code** | **string** |  |
**has_recorded_cost** | **bool** | False means no purchase cost has ever been recorded for this product -- every margin below is unknown, not zero. |
**trend** | [**\FlowHunt\Model\AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend**](AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend.md) |  |
**price_study** | [**\FlowHunt\Model\AmICitedEshopPriceStudy**](AmICitedEshopPriceStudy.md) | Dispersion, price bands and price steps, read at the line level over their own long lookback rather than this window. |
**partners** | [**\FlowHunt\Model\AmICitedEshopProductPartner[]**](AmICitedEshopProductPartner.md) | What this product is bought with, strongest lift first. Empty when no pairing of it reaches the floor, which is the common case for a product in a wide catalogue. | [optional]
**partner_baskets** | **int** | Orders holding this product at all. The denominator of every attach rate above. | [optional] [default to 0]
**partner_min_baskets** | **int** | Orders a pairing had to reach to appear here, stated so a missing partner is not mistaken for a partner never bought together. | [optional] [default to 0]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
