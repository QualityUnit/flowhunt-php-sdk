# # NetworkDomainSchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **string** |  |
**own** | **bool** | One of the AmICited domain&#39;s own hosts |
**partners** | [**\FlowHunt\Model\PartnerRefSchema[]**](PartnerRefSchema.md) | Partners offering the domain; it is drawn under the first | [optional]
**scanned** | **bool** | False for a domain added to a partner after the last scan |
**profile** | [**\FlowHunt\Model\DomainProfileSchema**](DomainProfileSchema.md) |  | [optional]
**swaps_with_you** | **bool** | The AmICited domain and this one link both ways | [optional] [default to false]
**risk** | [**\FlowHunt\Model\LinkRiskSchema**](LinkRiskSchema.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
