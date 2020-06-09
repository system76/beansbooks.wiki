# Beans_Vendor_Purchase_Search
Search for vendor purchases.
***
## Parameters
* auth_uid (required) INTEGER - The ID for your API key.

* auth_key (required) STRING - The API key.

* auth_expiration (required) INTEGER - Unique ID tied to your key; changes if you reset your key.

* sort_by (optional) STRING - The sort pattern for the returned results: 'newest', 'oldest'

* page (optional) INTEGER - The page to return.

* page_size (optional) INTEGER - The number of results on each page.

* search_vendor_id (optional) INTEGER - Limit the search to a specific Beans_Vendor.

* keywords (optional) STRING - A generic query string that will be compared to both vendors ( name, company name, phone number ) and purchases ( total, Purchase Number, Order Number, PO Number, and Quote Number ).

* invoiced (optional) BOOLEAN - Whether or not the purchase has been invoiced.  Can be true or false.

* sent (optional) BOOLEAN - Whether or not the purchase has been sent in its current form.  Can be true or false.

* past_due (optional) BOOLEAN - Whether or not the purchase is past due.  Can be true or false.

* has_balance (optional) BOOLEAN - Whether or not the purchase has a balance.  Can be true or false.

* date_created_before (optional) STRING - Search purchases created before a YYYY-MM-DD date.

* date_created_after (optional) STRING - Search purchases created after a YYYY-MM-DD date.

* date_billed_before (optional) STRING - Search purchases billed before a YYYY-MM-DD date.

* date_billed_after (optional) STRING - Search purchases billed after a YYYY-MM-DD date.

*** 
## Returns
* purchases ARRAY - An array of Beans_Vendor_Purchase.

* total_results INTEGER - Total number of results.

* sort_by STRING - The sort method used in the returned results.

* pages INTEGER - The total number of pages of results.

* page INTEGER - The currently returned page index.

