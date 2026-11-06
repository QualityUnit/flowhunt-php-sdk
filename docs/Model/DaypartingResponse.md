# # DaypartingResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **string** |  |
**currency_code** | **string** |  |
**realized_order_share_unavailable_reason** | **string** |  |
**hours** | [**\FlowHunt\Model\DaypartingHourResponse[]**](DaypartingHourResponse.md) |  |
**weekday_hours** | [**\FlowHunt\Model\DaypartingWeekdayHourResponse[]**](DaypartingWeekdayHourResponse.md) |  |
**days_of_month** | [**\FlowHunt\Model\DaypartingDayOfMonthResponse[]**](DaypartingDayOfMonthResponse.md) |  |
**filter_options** | [**\FlowHunt\Model\MetaFilterOptionsResponse**](MetaFilterOptionsResponse.md) |  |
**window_totals** | [**\FlowHunt\Model\ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional]
**hour_comparisons** | [**\FlowHunt\Model\ComparisonResponseDaypartingHourResponse[]**](ComparisonResponseDaypartingHourResponse.md) |  | [optional]
**day_of_month_comparisons** | [**\FlowHunt\Model\ComparisonResponseDaypartingDayOfMonthResponse[]**](ComparisonResponseDaypartingDayOfMonthResponse.md) |  | [optional]
**day_of_month_comparison_unavailable_reason** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
