# # RobotsAnalysisSchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fetched** | **bool** |  | [optional] [default to false]
**http_status** | **int** |  | [optional]
**error** | **string** |  | [optional]
**bots** | [**\FlowHunt\Model\RobotsBotSchema[]**](RobotsBotSchema.md) |  | [optional]
**sitemaps** | **string[]** |  | [optional]
**sitemaps_in_robots** | **bool** |  | [optional] [default to false]
**sitemaps_loaded** | **int** |  | [optional] [default to 0]
**sitemaps_failed** | **int** |  | [optional] [default to 0]
**sitemap_urls_total** | **int** |  | [optional] [default to 0]
**sitemap_last_checked_at** | **string** |  | [optional]
**sitemaps_oversized** | **int** |  | [optional] [default to 0]
**robots_conflicts_checked** | **bool** |  | [optional] [default to false]
**robots_disallowed_count** | **int** |  | [optional]
**robots_disallowed_samples** | **string[]** |  | [optional]
**robots_bot_conflicts** | [**\FlowHunt\Model\RobotsBotConflictSchema[]**](RobotsBotConflictSchema.md) |  | [optional]
**sitemaps_disallowed** | **string[]** |  | [optional]
**sitemaps_cross_host** | **string[]** |  | [optional]
**off_host_url_count** | **int** |  | [optional] [default to 0]
**content_signals** | **array<string,string>** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
