# Read and Write Messages

The Radix Messaging module is a thin layer written on top of the payload atom allowing one to send encrypted messages from one address to another.

## Read messages

To read messages sent to an address, you will need to have a [Radix Identity](Create-a-Radix-Identity).

With that address you can then subscribe to and decrypt messages sent to that address via the Messaging module:

```
ECPublicKey myPublicKey = myIdentity.getPublicKey();
RadixAddress myAddress =
	RadixUniverse.getInstance().getAddressFrom(radixIdentity.getPublicKey());
RadixMessaging.getInstance()
    .getMessagesOf(myAddress)
    .decrypt(myIdentity)
    .subscribe(System.out::println);
```

## Write messages

First obtain the address you want to send a message to:

```
// Example of another address
RadixAddress toAddress = new RadixAddress("JGHhFVpkgwbQdiQeSHFxREfUiyHWzYQew3wkFRxeb5MjWTx1oi7");
```

Then create your encrypted message and `encryptSignAndSend`. This will send your message to the Radix Network. Use `subscribe` to follow the state of your message from submission to acceptance by the network.

```
RadixMessaging.getInstance()
    .createEncryptedMessage()
    .from(myAddress)
    .to(toAddress)
    .message("Hello world!")
    .encryptSignAndSend(myIdentity)
    .subscribe(System.out::println);