# # RunnerLogRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**text** | **string** | A streaming log line the runner wants to surface in the issue&#39;s comments timeline. Each call appends one comment with &#x60;comment_type&#x3D;runner_log&#x60;. The server treats these as progress heartbeats too — the stall reaper resets when one arrives. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
