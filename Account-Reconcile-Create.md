# Beans_Account_Reconcile_Create

Reconcile a statement on an account.
## Parameters
* auth_uid 	INTEGER The ID for your API key.
* auth_key 	STRING The API key.
* auth_expiration 	INTEGER Unique ID tied to your key; changes if you reset your key.
* account_id 	The ID of the Beans_Account being reconciled.
* date 	The statement date.
* balance_start 	The starting balance for the statement.
* balance_end 	The ending balance for the statement.
* account_transaction_ids 	An array of IDs representing the included Beans_Account_Transaction being reconciled.
## Returns
* account_reconcile 	The resulting Beans_Account_Reconcile. 