# Beans_Customer_Sale_Update_Address
Update the address information on a sale.  This is useful if you want to only update a single attribute without having to re-create or update the entire sale.
***
## Parameters
* auth_uid (required) INTEGER - The ID for your API key.

* auth_key (required) STRING - The API key.

* auth_expiration (required) INTEGER - Unique ID tied to your key; changes if you reset your key.

* id (required) INTEGER - The ID of the Beans_Customer_Sale to update.

* billing_address_id (optional) INTEGER - The ID of the Beans_Customer_Address to assign for the billing address.

* shipping_address_id (optional) INTEGER - The ID of the Beans_Customer_Address to assign for the shipping address.

*** 
## Returns
* sale OBJECT - The updated Beans_Customer_Sale.

