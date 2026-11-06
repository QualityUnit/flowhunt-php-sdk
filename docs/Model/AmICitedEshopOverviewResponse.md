# # AmICitedEshopOverviewResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_connected** | **bool** |  |
**platform** | **string** |  |
**sync_state** | **string** |  |
**last_success_at** | **\DateTime** |  |
**last_error** | **string** |  |
**covered_from** | **\DateTime** |  |
**covered_to** | **\DateTime** |  |
**reporting_currency_code** | **string** |  |
**has_cost_inputs** | **bool** |  |
**cost_input_period_count** | **int** |  |
**product_cost_count** | **int** |  |
**order_status_count** | **int** |  |
**unmapped_order_statuses** | **int** |  |
**payment_method_count** | **int** |  |
**unmapped_payment_methods** | **int** |  |
**connected_ad_platforms** | **string[]** |  |
**stores_customer_identity** | **bool** |  |
**refunds_available** | **bool** |  |
**refunds_unavailable_reason** | **string** |  |
**gaps** | **string[]** |  |
**blocking_gaps** | **string[]** | The subset of gaps that leave every report with nothing real to show. The shell renders these instead of the reports; the rest ride along as warnings on the figures they affect. |
**is_reportable** | **bool** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
