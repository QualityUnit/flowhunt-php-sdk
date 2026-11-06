# # MetricImpactSchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metric** | [**\FlowHunt\Model\ImpactMetricSchema**](ImpactMetricSchema.md) |  |
**status** | [**\FlowHunt\Model\ImpactStatus**](ImpactStatus.md) |  |
**reason** | [**\FlowHunt\Model\ImpactReason**](ImpactReason.md) |  |
**available_through** | **\DateTime** |  |
**currency_code** | **string** |  |
**baseline** | [**\FlowHunt\Model\WindowMeasurementSchema**](WindowMeasurementSchema.md) |  |
**lead_up** | [**\FlowHunt\Model\WindowMeasurementSchema**](WindowMeasurementSchema.md) |  |
**after** | [**\FlowHunt\Model\WindowMeasurementSchema**](WindowMeasurementSchema.md) |  |
**lead_vs_baseline_pct** | **float** |  |
**lead_vs_baseline_abs** | **float** |  |
**lead_percent_reason** | [**\FlowHunt\Model\ImpactReason**](ImpactReason.md) |  |
**after_vs_baseline_pct** | **float** |  |
**after_vs_baseline_abs** | **float** |  |
**after_percent_reason** | [**\FlowHunt\Model\ImpactReason**](ImpactReason.md) |  |
**daily** | [**\FlowHunt\Model\ImpactDailyPointSchema[]**](ImpactDailyPointSchema.md) |  |
**yoy** | [**\FlowHunt\Model\YoyMeasurementSchema**](YoyMeasurementSchema.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
