# # AmICitedEshopSegmentCustomersResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customers** | [**\FlowHunt\Model\AmICitedEshopSegmentCustomer[]**](AmICitedEshopSegmentCustomer.md) |  |
**total** | **int** | Customers matching the filter, not the page — so the table can say how far through the segment the reader is. |
**offset** | **int** |  |
**limit** | **int** |  |
**max_page_size** | **int** |  |
**recency** | [**\FlowHunt\Model\AmICitedEshopSegmentRecencyBand[]**](AmICitedEshopSegmentRecencyBand.md) | How the whole filter is distributed by days since the last order — the segment&#39;s shape, not the page&#39;s. |
**currency_code** | **string** |  |
**stores_customer_identity** | **bool** | False when this shop imports its customers anonymised, in which case every identity field carries the mask and the export is off. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
