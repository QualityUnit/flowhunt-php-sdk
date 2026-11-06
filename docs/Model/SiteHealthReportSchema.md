# # SiteHealthReportSchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**score** | **int** |  | [optional]
**pillars** | [**\FlowHunt\Model\SiteHealthPillarScoreSchema[]**](SiteHealthPillarScoreSchema.md) |  |
**checks** | [**\FlowHunt\Model\SiteHealthCheckSchema[]**](SiteHealthCheckSchema.md) |  |
**pages** | [**\FlowHunt\Model\SiteHealthPageSchema[]**](SiteHealthPageSchema.md) |  |
**robots** | [**\FlowHunt\Model\SiteHealthRobotsSchema**](SiteHealthRobotsSchema.md) |  | [optional]
**sitemap** | [**\FlowHunt\Model\SiteHealthSitemapSchema**](SiteHealthSitemapSchema.md) |  | [optional]
**llms_txt** | [**\FlowHunt\Model\SiteHealthLlmsTxtSchema**](SiteHealthLlmsTxtSchema.md) |  | [optional]
**crux** | [**\FlowHunt\Model\SiteHealthCruxSchema**](SiteHealthCruxSchema.md) |  | [optional]
**fixes** | [**\FlowHunt\Model\SiteHealthFixSchema[]**](SiteHealthFixSchema.md) |  |
**sampled_count** | **int** |  | [optional] [default to 0]
**duration_ms** | **int** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
