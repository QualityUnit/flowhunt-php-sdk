# # ImageInferenceRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**base_model** | [**\FlowHunt\Model\BaseFoundationModel**](BaseFoundationModel.md) | The base model to use for inference |
**prompt** | **string** | The prompt to use for inference |
**number_of_outputs** | **int** | The number of outputs to generate | [optional] [default to 1]
**aspect_ratio** | [**\FlowHunt\Model\AspecRatio**](AspecRatio.md) | The aspect ratio of the output images | [optional]
**steps** | **int** |  | [optional]
**guidance_scale** | **float** |  | [optional]
**styles** | **string[]** | The list of styles to use in the inference process | [optional]
**effects** | **string[]** | The list of effects to use in the inference process | [optional]
**use_ai_agent** | **bool** | Whether to use the AI agent in the inference process | [optional] [default to false]
**reference_images** | **string[]** |  | [optional]
**reference_videos** | **string[]** |  | [optional]
**duration** | **int** |  | [optional]
**resolution** | **string** |  | [optional]
**generate_audio** | **bool** |  | [optional]
**start_image** | **string[]** |  | [optional]
**last_frame** | **string[]** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
