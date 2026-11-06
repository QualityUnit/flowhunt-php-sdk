# # AmICitedEshopWeatherResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uplifts** | [**\FlowHunt\Model\AmICitedEshopWeatherUplift[]**](AmICitedEshopWeatherUplift.md) |  |
**overlay** | [**\FlowHunt\Model\AmICitedEshopWeatherDay[]**](AmICitedEshopWeatherDay.md) |  |
**correlations** | [**\FlowHunt\Model\AmICitedEshopWeatherCorrelation[]**](AmICitedEshopWeatherCorrelation.md) |  |
**currency_code** | **string** |  |
**places** | [**\FlowHunt\Model\AmICitedEshopWeatherPlace[]**](AmICitedEshopWeatherPlace.md) | The markets read, largest first. Empty when none could be placed, which is the one state with trade and no sky. | [optional]
**covered_revenue_share** | **float** | Share of the window&#39;s whole revenue those markets carry, 0 to 1. Below one when the tail was left out or a town could not be placed. | [optional] [default to 0.0]
**minimum_paired_days** | **int** | Days an outcome needs before a coefficient is computed at all, so a caller can say why a thin series was not measured. | [optional] [default to 28]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
