# # AmICitedEshopSettingsUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reporting_currency_code** | **string** | ISO 4217 code every stored amount is denominated in. Chosen once: changing it would make totals spanning the change meaningless. |
**reporting_timezone** | **string** | IANA zone name the shop&#39;s own hours are read in, for example Europe/Bratislava. Every stored timestamp stays UTC; this decides the hour the day-and-hour reports group on, so a shop sees the clock its staffing and campaigns run on. Defaults to UTC. | [optional] [default to 'UTC']
**store_customer_identity** | **bool** | Whether this shop&#39;s customers may be stored as themselves. False -- the default -- keeps the importer&#39;s standing behaviour: an HMAC of the email and no personal data at all. | [optional] [default to false]
**fx_rates** | **array<string,float>** | Optional manual overrides, shop currency to reporting currency. Rates otherwise come from the ECB&#39;s published series, at the rate that applied on each order&#39;s own day; supply one here only for a currency the ECB does not quote. The rate applied to an order is stamped on its row at import, so edits only affect later imports. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
