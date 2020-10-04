## Goal
Retrieve all details from an Order, from its PayPal ID.

## Syntax
```php
$myClass = new DrellerPayPal($clientID, $clientSecret, true);
$order = $myClass->getOrderDetails($orderID);
```
Then, you can use `$order` as an array:  
```php
echo $order['status'];
```

## Response
Check the Response Body here: https://developer.paypal.com/docs/api/orders/v2/#orders-get-response