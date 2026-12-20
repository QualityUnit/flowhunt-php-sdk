# # OnboardingStateResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**completed** | **bool** | Whether the user finished the welcome screen. |
**primary_goal** | [**\FlowHunt\Model\OnboardingPrimaryGoal**](OnboardingPrimaryGoal.md) |  | [optional]
**completed_at** | **string** |  | [optional]
**amicited_integrations** | [**\FlowHunt\Model\AmICitedOnboardingIntegration[]**](AmICitedOnboardingIntegration.md) | Integrations the user asked for in the AmICited wizard. | [optional]
**aistudio_integrations** | [**\FlowHunt\Model\AIStudioOnboardingIntegration[]**](AIStudioOnboardingIntegration.md) | Systems the user asked their chatbot to reach in the AI Studio wizard. | [optional]
**aistudio_completed** | **bool** | Whether the user finished the AI Studio chatbot wizard. | [optional] [default to false]
**phone_number** | **string** |  | [optional]
**acquisition_channel** | [**\FlowHunt\Model\AcquisitionChannel**](AcquisitionChannel.md) |  | [optional]
**acquisition_channel_other** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
