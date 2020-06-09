# Beans_Tax_Prep
Prepares information to be able to create a tax payment.
***
## Parameters
* auth_uid (required) INTEGER - The ID for your API key.

* auth_key (required) STRING - The API key.

* auth_expiration (required) INTEGER - Unique ID tied to your key; changes if you reset your key.

* id (required) INTEGER - The ID of the Beans_Tax being paid.

* date_start (required) STRING - Inclusive YYYY-MM-DD date ( i.e. >= date_start )

* date_end (required) STRING - Inclusive YYYY-MM-DD date ( i.e. <= date_end )

* payment_id (optional) INTEGER - The ID of a Beans_Tax_Payment to ignore when tabulating totals.  Useful if updating a previous payment.

*** 
## Returns
* tax OBJECT - The applicable Beans_Tax.

* date_start STRING - 

* date_end STRING - 

* taxes OBJECT - The applicable taxes for the given period.
  * paid OBJECT - The taxes that have already been paid during this period.  Includes invoiced and refunded - objects - each with line_amount, line_taxable_amount, amount and exemptions.

  * due OBJECT - The taxes that have already been paid during this period.  Includes invoiced and refunded - objects - each with line_amount, line_taxable_amount, amount and exemptions.

* paid OBJECT - The taxes that have already been paid during this period.  Includes invoiced and refunded - objects - each with line_amount, line_taxable_amount, amount and exemptions.

* due OBJECT - The taxes that have already been paid during this period.  Includes invoiced and refunded - objects - each with line_amount, line_taxable_amount, amount and exemptions.

