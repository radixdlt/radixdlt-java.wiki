# Send and Receive Tokens

The Radix Tokens module is a thin layer written on top of the transaction atom allowing one to send and receive tokens.

## Retrieve balance

The balance for any [address](create-radix-address) is viewable by anyone.

To subscribe to a realtime view of the current balance:

```
RadixTokens.getInstance()
    .wallet(myAddress)
    .balance()
    .subscribe(System.out::println);
```

## Send tokens

First obtain the address you want to send tokens to:

```
// Example of another address
RadixAddress toAddress = new RadixAddress("JGHhFVpkgwbQdiQeSHFxREfUiyHWzYQew3wkFRxeb5MjWTx1oi7");
```