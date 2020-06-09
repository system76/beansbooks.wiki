# Beans_Customer_Create
Create a new customer.
***
## Parameters
* auth_uid (required) INTEGER - The ID for your API key.

* auth_key (required) STRING - The API key.

* auth_expiration (required) INTEGER - Unique ID tied to your key; changes if you reset your key.

* first_name (required) STRING - 

* last_name (required) STRING - 

* company_name (optional) STRING - 

* email (optional) STRING - 

* phone_number (optional) STRING - 

* fax_number (optional) STRING - 

* default_account_id (optional) INTEGER - The ID of the AR Beans_Account to default to for sales.

*** 
## Returns
* customer OBJECT - The resulting Beans_Customer.

