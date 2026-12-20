# # LinkPartnerSchema

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**partner_id** | **string** |  |
**name** | **string** |  |
**email** | **string** |  | [optional]
**company** | **string** |  | [optional]
**website** | **string** |  | [optional]
**linkedin** | **string** |  | [optional]
**x** | **string** |  | [optional]
**phone** | **string** |  | [optional]
**note** | **string** |  | [optional]
**offered_domains** | [**\FlowHunt\Model\LinkPartnerOfferedDomainSchema[]**](LinkPartnerOfferedDomainSchema.md) |  | [optional]
**offered_domain_count** | **int** |  | [optional] [default to 0]
**total_links** | **int** |  | [optional] [default to 0]
**active_links** | **int** |  | [optional] [default to 0]
**stage** | [**\FlowHunt\Model\LinkPartnerStage**](LinkPartnerStage.md) |  | [optional]
**next_follow_up_on** | **\DateTime** |  | [optional]
**follow_up_due** | **bool** | The follow-up date is today or has passed | [optional] [default to false]
**economics** | [**\FlowHunt\Model\LinkPartnerEconomicsSchema**](LinkPartnerEconomicsSchema.md) |  | [optional]
**is_public** | **bool** | A user&#39;s public profile every AmICited user sees, not the workspace&#39;s own partner | [optional] [default to false]
**owned_by_me** | **bool** | The public profile is the caller&#39;s own, so they may change it | [optional] [default to false]
**published** | **bool** |  | [optional]
**created_at** | **string** |  |
**updated_at** | **string** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
