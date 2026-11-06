# # AmICitedReportScheduleCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** | The tracked domain the reports are about |
**name** | **string** |  |
**report_slugs** | **string[]** | Which reports the email links to, as &#x60;report_link&#x60; slugs such as &#x60;reports_striking_distance&#x60; or &#x60;dashboard&#x60;. Each link opens the report with the email&#39;s period as its window. |
**frequency** | [**\FlowHunt\Model\ReportScheduleFrequency**](ReportScheduleFrequency.md) | weekly covers the last 7 days, monthly the last calendar month |
**send_hour_utc** | **int** | Hour of the day (UTC) the email goes out | [optional] [default to 8]
**recipient_user_ids** | **string[]** | Workspace member user ids that receive the email |
**enabled** | **bool** |  | [optional] [default to true]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
