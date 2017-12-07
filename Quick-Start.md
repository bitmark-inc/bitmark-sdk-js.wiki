This guide will walk you through the basics of interacting with Bitmark blockchain via the SDK.

## Create an account
Within the Bitmark system, an account represents any entity capable of creating and owning property, whether individuals, institutions, or organizations. To create an account:

```
var Account = bitmarkSDK.Account;
var account = new Account();
```

New accounts will be created in `testnet` by default, so the related operations will be recorded in an alternative Bitmark blockchain which is designed for testing. To create an account in the actual chain, specify the network:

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
The record describes the open information related to an asset: `name` and `metadata`. Each asset record can be uniquely identified by the asset ID, which is derived from the fingerprint of the file by [SHA3-512 hash](https://en.wikipedia.org/wiki/SHA-3). As a means for avoiding data duplication and thereby minimizing blockchain size, an asset can only be registered once in the Bitmark blockchain. The account who successfully registers an asset in the blockchain is called as `registrant`.

### asset file
The registrant can determine the accessibility of an asset, either `public` or `private`. The following table describes the differences.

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

For Alice to issue bitmarks for an asset, specify the asset and the number of bitmarks:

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
    "bitmarks": [
        {
            "owner": "e1pFRPqPhY2gpgJTpCiwXDnVeouY9EjHY6STtKwdN6Z4bp4sog",
            "asset_id": "b66dea122c660bd0c4693e327ad8fa4b75b867438044cdebe67409d208ccc5d08474acffc3ccc89b993e693a0b16d478767d55cf450f492c174e6212ef5eb38f",
            "id": "e063ebfd7fef952ae15de69fd055e44c51718c9db5bc7e24428f0a2adc60cfa9",
            "issuer": "e1pFRPqPhY2gpgJTpCiwXDnVeouY9EjHY6STtKwdN6Z4bp4sog"
        },
        {
            "owner": "e1pFRPqPhY2gpgJTpCiwXDnVeouY9EjHY6STtKwdN6Z4bp4sog",
            "asset_id": "b66dea122c660bd0c4693e327ad8fa4b75b867438044cdebe67409d208ccc5d08474acffc3ccc89b993e693a0b16d478767d55cf450f492c174e6212ef5eb38f",
            "id": "54017ad06ee2dd69564ac39ed1515ac604f2748da8a4d6b95c5451b4bd57e7f4",
            "issuer": "e1pFRPqPhY2gpgJTpCiwXDnVeouY9EjHY6STtKwdN6Z4bp4sog"
        },
        {
            "owner": "e1pFRPqPhY2gpgJTpCiwXDnVeouY9EjHY6STtKwdN6Z4bp4sog",
            "asset_id": "b66dea122c660bd0c4693e327ad8fa4b75b867438044cdebe67409d208ccc5d08474acffc3ccc89b993e693a0b16d478767d55cf450f492c174e6212ef5eb38f",
            "id": "b09ee9bef5772ee6eb3f6418a0d8d9cc456ad351a479d58a6ec5e366ad10d404",
            "issuer": "e1pFRPqPhY2gpgJTpCiwXDnVeouY9EjHY6STtKwdN6Z4bp4sog"
        }
    ],
    "assets": [
        {
            "id": "b66dea122c660bd0c4693e327ad8fa4b75b867438044cdebe67409d208ccc5d08474acffc3ccc89b993e693a0b16d478767d55cf450f492c174e6212ef5eb38f",
            "name": "test file",
            "fingerprint": "01e6f433eb09252d83f3ba06a9074933ed559cbea96da306edb44ada01a38be47b82b3f4ac0153723951175a7a2dd766c5be6523c08f61a84395aa5b12c984efef",
            "metadata": {
                "date": "2017-12-06",
                "target": "issue"
            },
            "registrant": "e1pFRPqPhY2gpgJTpCiwXDnVeouY9EjHY6STtKwdN6Z4bp4sog",
        }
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
alice.transfer(bitmarks[0].id, bob);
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
