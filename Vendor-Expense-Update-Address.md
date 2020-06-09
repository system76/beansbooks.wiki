# Beans_Vendor_Expense_Update_Address
Update the address information on an expense.  This is useful if you want to only update a single attribute without having to re-create or update the entire expense.
***
## Parameters
* auth_uid (required) INTEGER - The ID for your API key.

* auth_key (required) STRING - The API key.

* auth_expiration (required) INTEGER - Unique ID tied to your key; changes if you reset your key.

* id (required) INTEGER - The ID of the Beans_Vendor_Expense to update.

* remit_address_id (optional) INTEGER - The ID of the Beans_Vendor_Address to assign for the remit address.

*** 
## Returns
* expense OBJECT - The updated Beans_Vendor_Expense.

