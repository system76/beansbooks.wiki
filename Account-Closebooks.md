# Beans_Account_Closebooks

Close the books on a fiscal period.
## Parameters
* auth_uid 	INTEGER The ID for your API key.
* auth_key 	STRING The API key.
* auth_expiration 	INTEGER Unique ID tied to your key; changes if you reset your key.
* transfer_account_id 	The account to transfer retained earning to.
* date 	The last day of transactions to include in the fiscal time period.
## Returns
* transaction 	A Beans_Account_Transaction representing the transfer of retained earnings. 