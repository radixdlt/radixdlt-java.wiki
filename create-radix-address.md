# Create Radix Address

A Radix Address is an addressable label for a given Radix Universe unique to a public key. It is how anyone in your Radix Universe can send you transactions or messages or other atoms.

## Generate an address from a public key

To obtain an address, you must first [create or load an identity](Create-a-Radix-Identity).

You can then get your address by:

```
ECPublicKey myPublicKey = myIdentity.getPublicKey();
RadixAddress myAddress = RadixUniverse.getInstance()
                                 .getAddressFrom(radixIdentity.getPublicKey());
```

## Share your address

Your address is shareable as a Base58 encoded string:

```
System.out.println(myAddress.toString());
// Will display something like:
// JGHhFVpkgwbQdiQeSHFxREfUiyHWzYQew3wkFRxeb5MjWTx1oi7
```