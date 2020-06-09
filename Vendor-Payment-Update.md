# Beans_Vendor_Payment_Update
Update a vendor payment.
***
## Parameters
* auth_uid (required) INTEGER - The ID for your API key.

* auth_key (required) STRING - The API key.

* auth_expiration (required) INTEGER - Unique ID tied to your key; changes if you reset your key.

* id (required) INTEGER - The ID of the Beans_Vendor_Payment to update.

* payment_account_id (optional) INTEGER - The ID of the Beans_Account you are making this payment from.

* writeoff_account_id (optional) INTEGER - The ID of the Beans_Account to write off balances on.  This is required only if you have writeoff_balance as tru for any pruchases.

* adjustment_account_id (optional) INTEGER - The ID of the Beans_Account for an adjusting entry.

* amount (optional)  - DECIMAL The total payment amount being received.

* adjustment_amount (optional)  - DECIMAL The amount for an adjusting entry.

* date (optional) STRING - The date of the payment.

* number (optional) STRING - A reference number.

* description (optional) STRING - 

* check_number (optional) STRING - A transaction or check number.

* purchases (required) ARRAY - An array of objects representing the amount received for each sale.
  * purchase_id (required) INTEGER - The ID for the Beans_Vendor_Purchase being paid.

  * amount (required)  - DECIMAL The amount being paid.

  * invoice_number (optional) STRING - The invoice number being paid.

  * date_billed (optional) STRING - The bill date in YYYY-MM-DD format.

  * writeoff_balance (optional) BOOLEAN - Write off the remaining balance of the sale.

* purchase_id (required) INTEGER - The ID for the Beans_Vendor_Purchase being paid.

* amount (required)  - DECIMAL The amount being paid.

* invoice_number (optional) STRING - The invoice number being paid.

* date_billed (optional) STRING - The bill date in YYYY-MM-DD format.

* writeoff_balance (optional) BOOLEAN - Write off the remaining balance of the sale.

*** 
## Returns
* payment OBJECT - The updated Beans_Vendor_Payment.

