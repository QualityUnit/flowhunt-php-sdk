# # AmICitedAuthorityCorrelationResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**\FlowHunt\Model\AmICitedAuthorityCorrelationDateRangeResponse**](AmICitedAuthorityCorrelationDateRangeResponse.md) |  |
**coverage** | [**\FlowHunt\Model\AmICitedAuthorityCoverageResponse**](AmICitedAuthorityCoverageResponse.md) |  |
**bands** | [**\FlowHunt\Model\AmICitedAuthorityBandsResponse**](AmICitedAuthorityBandsResponse.md) |  |
**authority_heatmap** | [**\FlowHunt\Model\AmICitedAuthorityCorrelationCellResponse[]**](AmICitedAuthorityCorrelationCellResponse.md) |  | [optional]
**backlinks_heatmap** | [**\FlowHunt\Model\AmICitedAuthorityCorrelationCellResponse[]**](AmICitedAuthorityCorrelationCellResponse.md) |  | [optional]
**referring_domains_heatmap** | [**\FlowHunt\Model\AmICitedAuthorityCorrelationCellResponse[]**](AmICitedAuthorityCorrelationCellResponse.md) |  | [optional]
**points** | [**\FlowHunt\Model\AmICitedAuthorityHostResponse[]**](AmICitedAuthorityHostResponse.md) |  | [optional]
**authority_correlation** | **float** |  | [optional]
**backlinks_correlation** | **float** |  | [optional]
**referring_domains_correlation** | **float** |  | [optional]
**correlation_matrix** | [**\FlowHunt\Model\AmICitedAuthorityCorrelationPairResponse[]**](AmICitedAuthorityCorrelationPairResponse.md) |  | [optional]
**matrix_metrics** | **string[]** |  | [optional]
**min_pairs_for_correlation** | **int** |  |
**items** | [**\FlowHunt\Model\AmICitedAuthorityHostResponse[]**](AmICitedAuthorityHostResponse.md) |  | [optional]
**total** | **int** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
