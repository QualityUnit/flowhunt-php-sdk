# # ScheduledPrompt

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scheduled_prompt_id** | **string** |  |
**domain_id** | **string** |  |
**system_key** | **string** |  | [optional]
**name** | **string** |  |
**prompt** | **string** |  |
**prompt_version** | **int** |  |
**cron_expr** | **string** |  |
**timezone** | **string** |  |
**starts_on** | **\DateTime** |  | [optional]
**window_preset** | [**\FlowHunt\Model\WindowPreset**](WindowPreset.md) |  |
**model** | **string** |  |
**email_mode** | [**\FlowHunt\Model\EmailMode**](EmailMode.md) |  |
**status** | [**\FlowHunt\Model\ScheduledPromptStatus**](ScheduledPromptStatus.md) |  |
**paused_reason** | [**\FlowHunt\Model\PausedReason**](PausedReason.md) |  |
**paused_by_user_id** | **string** |  |
**paused_at** | **string** |  |
**next_run_at** | **string** |  |
**last_run_at** | **string** |  |
**created_by_user_id** | **string** |  |
**updated_by_user_id** | **string** |  |
**created_at** | **string** |  |
**updated_at** | **string** |  |
**active_run** | [**\FlowHunt\Model\ScheduledPromptRun**](ScheduledPromptRun.md) |  | [optional]
**last_run** | [**\FlowHunt\Model\ScheduledPromptRun**](ScheduledPromptRun.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
