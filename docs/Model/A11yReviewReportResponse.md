# # A11yReviewReportResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  |
**host** | **string** |  |
**is_homepage** | **bool** |  | [optional] [default to false]
**http_status** | **int** |  | [optional]
**fetch_error** | **string** |  | [optional]
**checks** | [**\FlowHunt\Model\A11yCheckResultSchema[]**](A11yCheckResultSchema.md) |  | [optional]
**score** | **float** |  |
**generated_at** | **string** |  |
**webmcp_detected** | **bool** |  | [optional] [default to false]
**webmcp_kind** | **string** |  | [optional] [default to 'none']
**webmcp_message** | **string** |  | [optional] [default to '']
**webmcp_tools** | [**\FlowHunt\Model\WebMcpToolSchema[]**](WebMcpToolSchema.md) |  | [optional]
**commerce_acp_detected** | **bool** |  | [optional] [default to false]
**commerce_ucp_detected** | **bool** |  | [optional] [default to false]
**commerce_protocols** | [**\FlowHunt\Model\CommerceProtocolSchema[]**](CommerceProtocolSchema.md) |  | [optional]
**robots** | [**\FlowHunt\Model\RobotsAnalysisSchema**](RobotsAnalysisSchema.md) |  | [optional]
**domain_registration** | [**\FlowHunt\Model\DomainRegistrationSchema**](DomainRegistrationSchema.md) |  | [optional]
**tls** | [**\FlowHunt\Model\TlsCertificateSchema**](TlsCertificateSchema.md) |  | [optional]
**common_crawl** | [**\FlowHunt\Model\CommonCrawlSchema**](CommonCrawlSchema.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
