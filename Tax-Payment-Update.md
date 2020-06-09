# Beans_Tax_Payment_Update
Update a tax payment.
***
## Parameters
* auth_uid (required) INTEGER - The ID for your API key.

* auth_key (required) STRING - The API key.

* auth_expiration (required) INTEGER - Unique ID tied to your key; changes if you reset your key.

* id (required) INTEGER - The ID of the Beans_Tax_Payment being updated.

* tax_id (required) INTEGER - The Beans_Tax this payment is being applied to.

* payment_account_id (required) INTEGER - The Beans_Account being used to pay the remittance.

* writeoff_account_id (optional) INTEGER - The Beans_Account that handles the write-off - only required if there is a writeoff_amount.

* amount (required)  - DECIMAL The total remitted.

* writeoff_amount (optional)  - DECIMAL The total amount to write-off.

* date (optional) STRING - The YYYY-MM-DD date for this payment.

* check_number (optional) STRING - 

* description (optional) STRING - A description for the transaction.

*** 
## Returns

