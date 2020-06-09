# Beans_Customer_Sale_Lookup
Look up a customer sale.
***
## Parameters
* auth_uid (required) INTEGER - The ID for your API key.

* auth_key (required) STRING - The API key.

* auth_expiration (required) INTEGER - Unique ID tied to your key; changes if you reset your key.

* id (required) INTEGER - The ID of the Beans_Customer_Sale to retrieve.

*** 
## Returns
* sale OBJECT - The Beans_Customer_Sale that was requested.

* transactions ARRAY - The Beans_Transaction objects tied to the sale.

