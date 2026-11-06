# # AmICitedEshopSettingsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reporting_currency_code** | **string** |  |
**reporting_timezone** | **string** | IANA zone the shop&#39;s day-and-hour reports are read in. Stored timestamps stay UTC; this decides only the hour a mart groups on, so changing it rebuilds partitions rather than re-importing. | [optional] [default to 'UTC']
**store_customer_identity** | **bool** | False means the importer stores no email, name or address for this shop -- a customer is an HMAC and nothing else. Stored as a decision rather than inferred from whether personal data exists, because &#39;we have none&#39; and &#39;we agreed to collect none&#39; look identical in the data and are not the same fact. | [optional] [default to false]
**fx_rates** | **array<string,float>** |  |
**updated_at** | **\DateTime** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
