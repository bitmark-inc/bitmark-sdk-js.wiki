This guide will walk you through the basics of interacting with Bitmark blockchain via the SDK.

## Create an account
Within the Bitmark system, an account represents any entity capable of creating and owning property, whether individuals, institutions, or organizations. To create an account:

```
var Account = bitmarkSDK.Account;
var account = new Account();
```

New accounts will be created in `testnet` by default, so the related operations will be recorded in an alternative Bitmark blockchain which is designed for testing. To create an account in the actual chain, switch `network` to `livenet`:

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
asset.loadFromFilePath('readme.txt', 'public').then(...);
```

## Issue bitmarks

For Alice to issue bitmarks for an asset, specify the **asset** and **quantity**, i.e., the number of bitmarks:

```
alice.issue(asset, 3)
  .then(function(result) {
    ...
  }
);
```

The result looks like this:

```
{
  asset: {
    fingerprint: '019cc1ecc18a31d4b9bddb7389ef2517992a64cc3eb51b1652feaf88daa12a8b00cc417612fb3a518747f888ce11e6681decd9c7bd67c6608b42625c16130a6cf4',
    name: 'Bitmark sdk documentation',
    metadata: 'author\u0000bitmark developers',
    registrant: 'f9eYfz8Wci2PjHkbbSnAg36fLWEm9Er9pLccWsh7mJHrsqG7dU',
    signature: 'd2d8f483bcdd79ea325e951edede90837751a0dea62c8dece00a69d1648875c3432eb56773d64fed3058f1ec7a69dd27117b1545526c2c72e5b1d9791b38340a',
    id: '1a9dbfd1d9371c3d3d7cbc5f6f260555fd3b85572ec6378cbd9d66d24c195eb90956a8077db06be7c3d55db6865d5da981defaff86ad7bed9021bbdffc84a058'
  },
  issues: [
    {
        owner: 'f9eYfz8Wci2PjHkbbSnAg36fLWEm9Er9pLccWsh7mJHrsqG7dU',
        signature: 'd0834a4ca0331811802bf388847a063285d03d5562bdad08efb8655b368cbf0ac953bfb8cd598052712dd967403d77771ae2334c2f492de8389be8541fa99906',
        asset: '1a9dbfd1d9371c3d3d7cbc5f6f260555fd3b85572ec6378cbd9d66d24c195eb90956a8077db06be7c3d55db6865d5da981defaff86ad7bed9021bbdffc84a058',
        nonce: 8369826061097596,
        id: '93cdab0e39330114a002161603544b2b054ee1cdc3bec77eeb2432fa5ba69813'
    },
    ...
  ]
}
```

The one who issues bitmarks is called as `issuer`, is the first owner of a bitmark. The issuer can issue multiple bitmarks for the same asset, thereby creating different properties from the same digital object, which could be seen like limited editions. In this example, there at most 3 different people who can own the property right to this asset, but currently they all belong to Alice.

<p align="center">
  <img width="640" src="https://raw.githubusercontent.com/bitmark-inc/bitmark-core-doc/master/Issue%20Bitmark%20(1).png">
</p>


## Transfer a bitmark

To transfer the bitmark, specify **bitmark ID** and **receiver's account**.

```
var bitmarkId = result['bitmarks'][0]['id'];
alice.transfer(bitmarkId, bob);
```

After the transfer transaction is confirmed, the current owner of the first bitmark becomes Bob.

<p align="center">
  <img width="640" src="https://raw.githubusercontent.com/bitmark-inc/bitmark-core-doc/master/Transfer%20Bitmark%20(1).png">
</p>


## Download an asset file

Use **bitmark ID** to download an asset file.

```
alice.downloadAsset(bitmarkId).then(...);
```
