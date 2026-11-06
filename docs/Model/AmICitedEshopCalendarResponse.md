# # AmICitedEshopCalendarResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**weekdays** | [**\FlowHunt\Model\AmICitedEshopCalendarSlot[]**](AmICitedEshopCalendarSlot.md) |  |
**day_types** | [**\FlowHunt\Model\AmICitedEshopCalendarSlot[]**](AmICitedEshopCalendarSlot.md) | Slot 0 is weekdays, 1 weekend days and 2 public holidays. Each day counts once, a holiday is taken out of the weekday or weekend it fell on, and slot 2 is absent when no holiday fell in the window. |
**holidays** | [**\FlowHunt\Model\AmICitedEshopCalendarHoliday[]**](AmICitedEshopCalendarHoliday.md) |  |
**holidays_status** | **string** | not_configured: no market saved in Important events, so no day is a holiday. unavailable: the holiday feed could not be read, so holidays count as ordinary days. |
**days_of_month** | [**\FlowHunt\Model\AmICitedEshopCalendarSlot[]**](AmICitedEshopCalendarSlot.md) |  |
**months** | [**\FlowHunt\Model\AmICitedEshopCalendarSlot[]**](AmICitedEshopCalendarSlot.md) |  |
**hours** | [**\FlowHunt\Model\AmICitedEshopCalendarSlot[]**](AmICitedEshopCalendarSlot.md) |  |
**heatmap** | [**\FlowHunt\Model\AmICitedEshopHeatmapCell[]**](AmICitedEshopHeatmapCell.md) |  |
**week_of_month** | [**\FlowHunt\Model\AmICitedEshopTradingDaySlot[]**](AmICitedEshopTradingDaySlot.md) |  |
**payday_window** | [**\FlowHunt\Model\AmICitedEshopTradingDaySlot[]**](AmICitedEshopTradingDaySlot.md) |  |
**currency_code** | **string** |  |
**min_occurrences_for_average** | **int** | Below this a slot is one observation, not an average. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
