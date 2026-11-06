# # AmICitedEshopSegmentTransition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_segment** | **string** |  |
**to_segment** | **string** |  |
**customers** | **int** |  |
**monetary_micros** | **int** | What these customers earned the shop between the two dates, not their lifetime worth. A cell that held its bucket without ordering carries zero, which is the fact. |
**contribution_micros** | **int** |  |
**is_acquisition** | **bool** |  |
**is_move** | **bool** | Whether these customers changed bucket. False for an acquisition, which had no bucket to change out of. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
