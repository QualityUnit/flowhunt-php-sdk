# # RunnerRegisterRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | User-friendly label for this runner (e.g. &#39;laptop&#39;, &#39;CI box&#39;). |
**working_directory** | **string** | Absolute path on the runner&#39;s host that tasks should execute in. Set once at &#x60;flowhunt runner register --dir &lt;path&gt;&#x60; time. |
**machine_fingerprint** | **string** |  | [optional]
**detected_agents** | **string[]** | Agents the daemon detected on the host via &#x60;which&#x60;. The runner&#39;s stored &#x60;kind&#x60; is derived from the first valid &#x60;RunnerKind&#x60; entry here so the CLI never has to declare its kind separately. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
