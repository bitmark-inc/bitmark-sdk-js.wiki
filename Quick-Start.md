This guide will walk you through the basics of interacting with Bitmark blockchain via the SDK.

## Create an account
Within the Bitmark system, an account represents any entity capable of creating and owning property, whether individuals, institutions, or organizations. To create an account:

```
var Account = bitmarkSDK.Account;
var account = new Account();
```

New accounts will be created in `testnet` by default, the related operations will be recorded in an alternative Bitmark blockchain which is designed for testing. To create an account in the actual chain, specify the network:

```
var account = new Account('livenet');
```

Here we create two accounts for Alice and Bob for the usage examples:

```
var alice = new Account();
var bob = new Account();
```

## Create an asset
An asset in the Bitmark system is composed of the record registered in the Bitmark blockchain and the actual file content on the internet, which is also hosted by Bitmark Inc.

### asset record
The record describes the open information related to an asset: `name` and `metadata`. Each asset record can be uniquely identified by the asset ID, which is derived from the fingerprint of the file by [SHA3-512 hash](https://en.wikipedia.org/wiki/SHA-3). As a means for avoiding data duplication and thereby minimizing blockchain size, an asset can only be registered once in the Bitmark blockchain. The account who successfully registers an asset in the blockchain is called as `registrant`.

### asset file
The registrant can determine the accessibility of an asset, either `public` or `private`. The following table describes the differences.

| accessibility | public    | private                                  |
|---------------|-----------|------------------------------------------|
| encryption    | NO        | YES                                      |
| access right  | every one | the issuer and the current bitmark owner |

| accessibility | encryption | access right                             |
|---------------|------------|------------------------------------------|
| public        | YES        | every one                                |
| private       | NO         | the issuer and the current bitmark owner |

We'll explain the concept `issuer` and `owner` in later sections.

To create an asset:
```
var Asset = bitmarkSDK.Asset;

asset = new Asset()
          .setName("Bitmark SDK tutorial")
          .setMetadata({'author': 'Bitmark SDK developers', 'date': '2017-11-15'});

asset.loadFromFilePath('readme.txt', 'public').then(...);
```

## Issue bitmarks

```
alice.issue(asset, 1).then(...);
```

## Transfer a bitmark

```
alice.transfer(bitmarkId, bob.getAcccountNumber().toString());
```

## Download an asset file

```
alice.downloadAsset(bitmarkId).then(...);
```
