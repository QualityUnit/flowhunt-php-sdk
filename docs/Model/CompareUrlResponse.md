# # CompareUrlResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_url** | **string** |  |
**ok** | **bool** |  |
**cited_ready** | **bool** |  | [optional] [default to true]
**n_elements** | **int** |  |
**distance_to_citation** | [**\FlowHunt\Model\DistanceToCitationSchema**](DistanceToCitationSchema.md) |  | [optional]
**nearest_rival** | [**\FlowHunt\Model\NearestRivalSchema**](NearestRivalSchema.md) |  | [optional]
**coverage** | [**\FlowHunt\Model\CompareCoverageRowSchema[]**](CompareCoverageRowSchema.md) |  | [optional]
**page_fit** | [**\FlowHunt\Model\PageFitSchema**](PageFitSchema.md) |  | [optional]
**missing_angles** | [**\FlowHunt\Model\MissingAngleSchema[]**](MissingAngleSchema.md) |  | [optional]
**winning_passage** | [**\FlowHunt\Model\WinningPassageSchema**](WinningPassageSchema.md) |  | [optional]
**citation_readiness** | **float** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
