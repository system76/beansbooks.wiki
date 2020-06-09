# Beans_Vendor_Purchase_Invoice
Convert a vendor purchase into an invoice ( age an invoice ).
***
## Parameters
* auth_uid (required) INTEGER - The ID for your API key.

* auth_key (required) STRING - The API key.

* auth_expiration (required) INTEGER - Unique ID tied to your key; changes if you reset your key.

* id (required) INTEGER - The ID for the Beans_Vendor_Purchase.

* date_billed (required) STRING - The bill date in YYYY-MM-DD for the invoice.

* invoice_number (optional) STRING - 

* so_number (optional) STRING - 

* invoice_amount (optional)  - DECIMAL The amount on the invoice ( if it differs from the purchase order total ).

* adjustment_description (optional) STRING - An explanation for the discrepency and adjusting entry.

* adjustment_account_id (optional) INTEGER - The ID of the Beans_Account that will handle the balance of the adjustment.

*** 
## Returns
* purchase OBJECT - The updated Beans_Vendor_Purchase.

