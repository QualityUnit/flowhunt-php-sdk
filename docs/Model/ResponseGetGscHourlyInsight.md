# # ResponseGetGscHourlyInsight

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **\DateTime** |  |
**end_date** | **\DateTime** |  |
**report** | **string** |  |
**model** | **string** |  |
**currency** | **string** |  | [optional]
**keywords** | [**\FlowHunt\Model\KeywordRevenueItem[]**](KeywordRevenueItem.md) |  |
**keyword_count** | **int** |  |
**attributed** | [**\FlowHunt\Model\RevenueShare**](RevenueShare.md) |  |
**hidden** | [**\FlowHunt\Model\RevenueShare**](RevenueShare.md) |  |
**unmatched** | [**\FlowHunt\Model\RevenueShare**](RevenueShare.md) |  |
**lag_buckets** | [**\FlowHunt\Model\LagBucketItem[]**](LagBucketItem.md) |  |
**organic_clicks** | **int** |  |
**revenue_per_click** | **float** |  | [optional]
**points** | [**\FlowHunt\Model\PaidPoint[]**](PaidPoint.md) |  |
**incidents** | [**\FlowHunt\Model\AnomalyIncident[]**](AnomalyIncident.md) |  |
**has_orders** | **bool** |  |
**events** | [**\FlowHunt\Model\EventImpact[]**](EventImpact.md) |  |
**window_hours** | **int** |  |
**timezone** | **string** |  |
**cells** | [**\FlowHunt\Model\DemandCellItem[]**](DemandCellItem.md) |  |
**countries** | [**\FlowHunt\Model\CountryHourItem[]**](CountryHourItem.md) |  |
**pulses** | [**\FlowHunt\Model\BrandPulse[]**](BrandPulse.md) |  |
**hours** | [**\FlowHunt\Model\PaidHourItem[]**](PaidHourItem.md) |  |
**intents** | [**\FlowHunt\Model\IntentTotal[]**](IntentTotal.md) |  |
**rows** | [**\FlowHunt\Model\NewPageItem[]**](NewPageItem.md) |  |
**history_start** | **string** |  | [optional]
**restricted** | **bool** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
