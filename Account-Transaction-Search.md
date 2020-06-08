# Beans_Account_Transaction_Search

Search for transactions.
## Parameters
* auth_uid 	INTEGER The ID for your API key.
* auth_key 	STRING The API key.
* auth_expiration 	INTEGER Unique ID tied to your key; changes if you reset your key.
* sort_by 	The sort pattern for the returned results: 'newest', 'oldest'
* page 	The page to return.
* page_size 	The number of results on each page.
* account_id 	The ID of the Beans_Account to restrict the search to.
* not_reconciled 	BOOLEAN to set restricting the search to unreconciled transactions.
* date 	Limit the search to a specific YYYY-MM-DD date.
* date_after 	Limit the search to transactions strictly after ( > ) a specific date.
* date_before 	Limit the search to transactions strictly before ( < ) a specific date.
* after_transaction_id 	Limit the search to transactions strictly after the one provided.
* before_transaction_id 	Limit the search to transactions strictly before the one provided.
## Returns
* transactions 	An array of Beans_Transaction.
* total_results 	Total number of results.
* sort_by 	The sort method used in the returned results.
* pages 	The total number of pages of results.
* page 	The currently returned page index. 