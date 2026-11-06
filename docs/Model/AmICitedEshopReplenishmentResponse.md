# # AmICitedEshopReplenishmentResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**candidates** | [**\FlowHunt\Model\AmICitedEshopReplenishmentCandidate[]**](AmICitedEshopReplenishmentCandidate.md) |  |
**currency_code** | **string** |  |
**eligible_total** | **int** | How many customer x product pairs were due before the cap was applied. |
**cut** | **int** | How many of them did not make this response -- zero when everyone due fit inside the cap. Stated so a capped list is never read as the whole one. |
**max_candidates** | **int** | The cap this response was cut to. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
