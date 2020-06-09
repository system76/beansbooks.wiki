# Beans_Vendor_Payment_Update_Check
Update a check number on a vendor payment.
***
## Parameters
* auth_uid (required) INTEGER - The ID for your API key.

* auth_key (required) STRING - The API key.

* auth_expiration (required) INTEGER - Unique ID tied to your key; changes if you reset your key.

* id (required) INTEGER - The ID of the Beans_Vendor_Payment to update.

* check_number (optional) STRING - A transaction or check number.

*** 
## Returns
* payment OBJECT - The updated Beans_Vendor_Payment.

