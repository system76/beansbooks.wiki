
# Beans_Account_Transaction_Match

Attempt to match Beans_Account_Transaction elements within a journal. This receive and returns a unique type of object for this particular use case.
## Parameters
* auth_uid 	INTEGER The ID for your API key.
* auth_key 	STRING The API key.
* auth_expiration 	INTEGER Unique ID tied to your key; changes if you reset your key.
* account_transactions 	An array of objects describing individual account transactions to match.
  * account_id 	The ID of the Beans_Account.
  * date 	The date of the transaction.
  * amount 	The amount of the transaction.
  * hash 	A unique identifier to match results with.
  * description 	A text description of the transaction.
## Returns
* account_transactions 	An array of objects representing matched transactions.
  * hash 	The hash that was originally submitted with the account transaction.
  * duplicate 	A boolean to declare if this is suspected of being an exact duplicate of another transaction.
  * transaction 	The matched Beans_Transaction if one was found.
