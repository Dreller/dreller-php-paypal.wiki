## Goal
Get the list of PayPal Transactions for your Account, for the last 30 days.

### IMPORTANT NOTE
The Transaction Search function don't allow to search for a period longer than 30 days.  This function is defaulted to search for transaction from now to "-30 days".

## Syntax
```php
$myClass = new DrellerPayPal($clientID, $clientSecret, true);
$transactions = $myClass->getTransactionsCurrent();

foreach( $transactions['transaction_details'] as $trans ){
  $tran = $trans['transaction_info'];
  echo $tran['transaction_status'];
}
```

## Response
Check the Response Body here: https://developer.paypal.com/docs/api/transaction-search/v1/#transactions-get-response