# Beans_Account_Calibrate

Calibrate the balances of an account in the case of a fatal error.

## Parameters
1. auth_uid 	INTEGER The ID for your API key.
1. auth_key 	STRING The API key.
1. auth_expiration 	INTEGER Unique ID tied to your key; changes if you reset your key.
1. id 	The id of the Beans_Account to calibrate.

## Returns
1. calibrated_account_ids 	ARRAY Accounts that had journal-entry balance corrections.
1. calibrated_form_ids 	ARRAY Forms that were calibrated by removing extraneous transactions.
