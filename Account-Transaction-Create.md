# Beans_Account_Transaction_Create

Create a new transaction in the journal.
## Parameters
* auth_uid 	INTEGER The ID for your API key.
* auth_key 	STRING The API key.
* auth_expiration 	INTEGER Unique ID tied to your key; changes if you reset your key.
* account_transactions 	An array of objects describing individual splits within the transaction.
  * account_id 	The ID of the Beans_Account.
  * amount 	The credit (+) or debit (-) to the account.
* date 	The date for the transaction.
* code 	A code to assign to the transaction for easy lookup.
* description 	A short string describing the transaction.
* reference 	The check ( or reference ) number tied to a transaction.
## Returns
* transaction 	The resulting Beans_Transaction. 