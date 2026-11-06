# # ImageInferenceResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**inference_id** | **string** | The ID of the inference |
**image_url_outputs** | **string[]** | The URL of the image |
**date_created** | **\DateTime** | The date the image was created |
**prompt** | **string** | The prompt used for the inference |
**styles** | **string[]** | The styles used for the inference |
**effects** | **string[]** | The effects used for the inference |
**aspect_ratio** | **string** | The aspect ratio of the output images |
**ai_model** | **string** | The AI model used for the inference |
**status** | **string** | The status of the inference |
**error_msg** | **string** |  | [optional]
**created_by** | [**\FlowHunt\Model\InferenceUserResponse**](InferenceUserResponse.md) |  | [optional]
**created_by_flow** | [**\FlowHunt\Model\InferenceFlowResponse**](InferenceFlowResponse.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
