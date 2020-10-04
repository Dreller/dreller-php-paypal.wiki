## Goal
This utility allow to translate a Transaction Status Code to something you can understand.  As you van see on [Transaction Search](https://developer.paypal.com/docs/api/transaction-search/v1/) (at the `transaction_status` details part), there is codes to identify transaction statuses. 
 This function gives you something more user-friendly.

## Syntax
```php
echo $myClass->transPayPalStatus('F');
```
Will output:  `Partially refunded`.

## More details
This function uses the file `PayPalStatusCodes.ini` as data source.  Each status is a property, used to 'translate' the code.