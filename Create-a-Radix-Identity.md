# Create an Identity

To interact with the Radix Ledger you will most likely need a private/public key pair in order to sign transactions and decrypt atoms. This is managed by the `RadixIdentity` interface.

## Generate or load an identity

To generate or load an identity:

```
RadixIdentity myIdentity = new SimpleRadixIdentity();
```

This will either generate a new private key and save it as a `my.key` file or if it already exists will load the private key into the `identity` object.

## Create a one-time use identity

There may be times when you wish to create an identity for one time use (e.g. anonymous purposes). To do so:

```
RadixIdentity myIdentity = new OneTimeUseIdentity();
```

This will generate a new private key but not save it and will be lost once your program exits.