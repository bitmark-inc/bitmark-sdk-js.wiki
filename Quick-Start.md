This guide will walk you through the basics of interacting with Bitmark blockchain via the SDK.

## Create an account
Within the Bitmark system, an account represents any entity capable of creating and owning property, whether individuals, institutions, or organizations. To create an account:

```javascript
var Account = bitmarkSDK.Account;
var account = new Account();
```

New accounts will be created in `testnet` by default, so the related operations will be recorded in an alternative Bitmark blockchain which is designed for testing. To create an account in the actual chain, switch `network` to `livenet`:

```javascript
var account = new Account('livenet');
```

Here we create two accounts for Alice and Bob for the usage examples:

```javascript
var alice = new Account();
var bob = new Account();
```

## Create an asset
An asset in the Bitmark system is composed of the record registered in the Bitmark blockchain and the actual file content on the internet, which is also hosted by Bitmark Inc.

<p align="center">
  <img width="640" src="https://raw.githubusercontent.com/bitmark-inc/bitmark-core-doc/master/Digital%20Asset%20(1).png">
</p>

### asset record
The record describes the open information related to an asset: `name` and `metadata`. Each asset record can be uniquely identified by the asset ID, which is derived from the fingerprint of the file by [SHA3-512 hash](https://en.wikipedia.org/wiki/SHA-3). As a means for avoiding data duplication and thereby minimizing blockchain size, **an asset can only be registered once in the Bitmark blockchain**. The account who successfully registers an asset in the blockchain is called as `registrant`.

### asset file
The registrant can determine the accessibility of an asset, either `public` or `private`. The following table describes the differences.

| accessibility | encryption | access right                             |
|---------------|------------|------------------------------------------|
| public        | YES        | every one                                |
| private       | NO         | the issuer and the current bitmark owner |

We'll explain the concept `issuer` and `owner` in later sections.

To create an asset:
```javascript
var Asset = bitmarkSDK.Asset;

// describe the asset
asset = new Asset()
          .setName("Bitmark SDK tutorial")
          .setMetadata({'author': 'Bitmark SDK developers', 'date': '2017-11-15'});

// load the asset file from specified path and assign the accessibility
asset.loadFile('readme.txt', 'public').then(...);
```

## Issue bitmarks

For Alice to issue bitmarks for an asset, specify the **asset** and **quantity**, i.e., the number of bitmarks:

```javascript
alice.issue(asset, 3).then(...);
```

The one who issues bitmarks is called as `issuer`, also the first owner of a bitmark. The issuer can issue multiple bitmarks for the same asset, thereby creating different properties from the same digital object, which could be seen like limited editions. In this example, there are at most 3 different people who can own the property right to the asset, but currently they all belong to Alice.

<p align="center">
  <img width="640" src="https://raw.githubusercontent.com/bitmark-inc/bitmark-core-doc/master/Issue%20Bitmark%20(1).png">
</p>


## Transfer a bitmark

Firstly we have to check if the bitmark is already transferrable.
```javascript
let result = await bitmarkSDK.API.getBitmark(bitmarkId, {"asset": true}, "testnet");
if result['bitmark']['status'] === 'confirmed' {
    // the bitmark is ready for the next transaction    
}
```

To transfer the bitmark, specify **bitmark ID** and **receiver's account**.

```javascript
var accountNo = bob.getAccountNumber().toString();
alice.transfer(bitmarkId, accountNo);
```

After the transfer transaction is confirmed, the current owner of the first bitmark becomes Bob.

<p align="center">
  <img width="640" src="https://raw.githubusercontent.com/bitmark-inc/bitmark-core-doc/master/Transfer%20Bitmark%20(1).png">
</p>


## Download an asset file

Use **bitmark ID** to download an asset file.

```javascript
alice.downloadAsset(bitmarkId).then(...);
```
