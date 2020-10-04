## Goal
This utility allow to translate a Transaction Event Code to something you can understand.  As you van see on [Transaction Event Codes](https://developer.paypal.com/docs/integration/direct/transaction-search/transaction-event-codes/), there is a lot of events, all encoded as Txxyy codes.  This function gives you something more user-friendly.

## Syntax
```php
echo $myClass->transPayPalEvent('T0006');
```
Will output:  `Payment / PayPal Checkout APIs`.

## More details
This function uses the file `PayPalEventCodes.ini` as data source.  As described on the PayPay website, each code can be splitted as:
```
T<event-group> event-type-code>
```
I have rebuilt all codes in a structured way:  each section is a group, each property is a code.  Each group have a `XX` property that act as a group name.