# Beans_Customer_Payment
A payment on one or more customer sales.
***
## Attributes
* id INTEGER - 

* number STRING - The check or reference number

* description STRING - 

* date STRING - 

* amount  - DECIMAL Total received.

* account_transactions ARRAY - An array of the Beans_Account_Transaction that make up this transaction.

* sale_payments ARRAY - An array of Beans_Customer_Payment_Sale representing the amounts paid on each sale.

* deposit_transaction OBJECT - The Beans_Transaction representing the split going into a cash account.

* writeoff_transaction OBJECT - The Beans_Transaction representing the writeoff transaction if it exists.

* adjustment_transaction OBJECT - The Beans_Transaction representing the adjustment transaction if it exists.

* reconciled BOOLEAN - Whether one or more of the account transactions was reconciled.

