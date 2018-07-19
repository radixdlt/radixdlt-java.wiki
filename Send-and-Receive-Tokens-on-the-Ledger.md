# Send and Receive Tokens

The Radix Tokens module is a thin layer written on top of the transaction atom allowing one to send and receive tokens.

## Retrieve balance

The balance for any [address](create-radix-address) is viewable by anyone.

To subscribe to a realtime view of the current balance:

```
RadixWallet.getInstance()
	.getXRDSubUnitBalance(myAddress)
	.subscribe(balance -> 
                System.out.println("My Balance: " + 
                        ((double)balance) / Asset.XRD.getSubUnits()));
```

## Send tokens

First obtain the address you want to send tokens to:

```
// Example of another address
RadixAddress toAddress = new RadixAddress("JGHhFVpkgwbQdiQeSHFxREfUiyHWzYQew3wkFRxeb5MjWTx1oi7");
```
Then simply use the below code to send a transaction and payload message
```
RadixWallet.getInstance()
	.transferXRD(AMOUNT * Asset.XRD.getSubUnits(), radixIdentity, toAddress, PAYLOAD)
	.subscribe(status -> System.out.println("Transaction " + status), 
		Throwable::printStackTrace
	);
```