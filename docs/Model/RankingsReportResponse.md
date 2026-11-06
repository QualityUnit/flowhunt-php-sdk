# # RankingsReportResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**week** | [**\FlowHunt\Model\RankingsWeekResponse**](RankingsWeekResponse.md) |  |
**report** | **string** |  |
**tier** | **string** |  |
**measures** | **string** |  |
**engine** | **string** |  |
**category** | **string** |  |
**intent** | **string** |  |
**period** | **string** |  |
**data_from** | **\DateTime** |  | [optional]
**data_to** | **\DateTime** |  | [optional]
**available_weeks** | **int** |  | [optional] [default to 0]
**data** | **array<string,mixed>** | The report&#39;s payload: &#x60;status&#x60; (ok, not_enough_data or collecting_data), its totals and its ranked &#x60;rows&#x60;. |
**license** | [**\FlowHunt\Model\RankingsLicenseResponse**](RankingsLicenseResponse.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
