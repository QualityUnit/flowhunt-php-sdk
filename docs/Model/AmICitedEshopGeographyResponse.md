# # AmICitedEshopGeographyResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**countries** | [**\FlowHunt\Model\AmICitedEshopMarket[]**](AmICitedEshopMarket.md) |  |
**cities** | [**\FlowHunt\Model\AmICitedEshopMarket[]**](AmICitedEshopMarket.md) |  |
**regions** | [**\FlowHunt\Model\AmICitedEshopMarket[]**](AmICitedEshopMarket.md) | Largest regions by revenue, keyed by country and region. |
**market_grain** | [**\FlowHunt\Model\MarketGrain**](MarketGrain.md) | The finest grain where at least one market reaches the order floor: city, else region, else country. |
**confidence** | [**\FlowHunt\Model\AmICitedEshopGeographyConfidence**](AmICitedEshopGeographyConfidence.md) |  |
**currency_code** | **string** |  |
**min_orders_for_confidence** | **int** | Shown in the UI, so the guardrail is stated rather than implied. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
