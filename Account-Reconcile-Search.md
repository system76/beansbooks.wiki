# Beans_Account_Reconcile_Search

Search through account reconciliations.
## Parameters
* auth_uid 	INTEGER The ID for your API key.
* auth_key 	STRING The API key.
* auth_expiration 	INTEGER Unique ID tied to your key; changes if you reset your key.
* sort_by 	The sort pattern for the returned results: 'newest', 'oldest'
* account_id 	The ID of the Beans_Account to restrict results to.
## Returns
* total_results 	Total number of results.
* sort_by 	The sort method used in the returned results.
* pages 	The total number of pages of results.
* page 	The currently returned page index.
* account_reconciles 	An array of Beans_Account_Reconcile. 