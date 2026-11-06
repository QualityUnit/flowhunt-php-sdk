# # AmICitedCampaignDiagnosticsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **\DateTime** |  |
**end_date** | **\DateTime** |  |
**currency_code** | **string** |  |
**metric** | **string** |  |
**ad_platform** | **string** |  |
**available_platforms** | **string[]** |  |
**capabilities** | [**\FlowHunt\Model\CampaignDiagnosticsCapabilityResponse[]**](CampaignDiagnosticsCapabilityResponse.md) |  |
**target_cpa_micros** | **float** |  |
**target_source** | **string** |  |
**method** | [**\FlowHunt\Model\CampaignDiagnosticsMethodResponse**](CampaignDiagnosticsMethodResponse.md) |  |
**window_includes_recent_days** | **bool** |  |
**counts** | [**\FlowHunt\Model\CampaignDiagnosticsCountsResponse**](CampaignDiagnosticsCountsResponse.md) |  |
**reach** | [**\FlowHunt\Model\CampaignDiagnosticsReachResponse**](CampaignDiagnosticsReachResponse.md) |  |
**zero_acquisition_stop_spend_micros** | **float** |  |
**boundaries** | [**\FlowHunt\Model\CampaignDiagnosticsBoundaryResponse[]**](CampaignDiagnosticsBoundaryResponse.md) |  |
**campaigns** | [**\FlowHunt\Model\CampaignDiagnosticResponse[]**](CampaignDiagnosticResponse.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
