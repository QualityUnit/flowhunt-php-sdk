# # FaqImportResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**successful** | [**\FlowHunt\Model\FaqResponse[]**](FaqResponse.md) | List of successfully imported FAQs |
**failed** | [**\FlowHunt\Model\FailedFaqItem[]**](FailedFaqItem.md) | List of FAQs that failed to import |
**sanitized** | [**\FlowHunt\Model\SanitizedFaqItem[]**](SanitizedFaqItem.md) | FAQs that imported successfully but had HTML/links stripped | [optional]
**total_attempted** | **int** | Total number of FAQs attempted |
**total_successful** | **int** | Number of successfully imported FAQs |
**total_failed** | **int** | Number of failed FAQs |
**total_sanitized** | **int** | Number of imported FAQs that had HTML/links stripped | [optional] [default to 0]
**created_categories** | [**\FlowHunt\Model\ImportedCategoryItem[]**](ImportedCategoryItem.md) | Categories the import created from the CSV&#39;s category column | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
