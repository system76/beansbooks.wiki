# Beans_Vendor_Purchase_Lookup
Look up a vendor purchase.
***
## Parameters
* auth_uid (required) INTEGER - The ID for your API key.

* auth_key (required) STRING - The API key.

* auth_expiration (required) INTEGER - Unique ID tied to your key; changes if you reset your key.

* id (required) INTEGER - The ID of the Beans_Vendor_Purchase to retrieve.

*** 
## Returns
* purchase OBJECT - The Beans_Vendor_Purchase that was requested.

* transactions ARRAY - An array of Beans_Transaction objects tied to the purchase.

