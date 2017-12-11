## Issue bitmarks

### Parameters
- `asset` (required): `bitmarkSDK.Asset` or asset ID
- `quantity` (required): the number of bitmarks to be issued

### Response
An array of issuance records.

#### Object Data Members
- `owner`: the account number representing of the account issuing the bitmark
- `signature`: signed hash for the issuance record
- `asset`: asset ID
- `nonce`: counter value that distinguishes between different issuances for the same asset value

#### Example
```javascript
[
  {
    owner: 'f9eYfz8Wci2PjHkbbSnAg36fLWEm9Er9pLccWsh7mJHrsqG7dU',
    signature: 'f01db74c3d6b4a936360ad3e8a5221f373f1295491b730c0ceced93537808e5ea15400af40f5ab17e01981961885f93a33fc8f53c7638a9448d0d2aaa7777809',
    asset: '846d99cb1d6f0dbfa1a78ddf316f81c6ec8bf57b27ee4d74f5a732f731b6c7d99c4a1a170526572966cc9b086bdfeb1ed29b95a8f1842f7cab9cadd97e2d5da9',
    nonce: 307624921111064
  }
]
```

## Issue bitmarks for the first time

```javascript
async function issueMyTutorial() {
  // create the asset and describe it
  let asset = new Asset()
    .setName('Bitmark SDK tutorial')
    .setMetadata({
      author: 'bitmark developers'
    });

  // load the asset file
  await asset.loadFile('./README.md', 'public');

  // issue 10 bitmarks for the asset
  await account.issue(asset, 10);
}
```

## Issue more bitmarks

- via asset ID [recommended]
  ```javascript
  var assetId = 'b66dea122c660bd0c4693e327ad8fa4b75b867438044cdebe67409d208ccc5d08474acffc3ccc89b993e693a0b16d478767d55cf450f492c174e6212ef5eb38f';
  async function issueMoreByAssetId() {
    await account.issue(assetId, 100);
  }
  ```

- via asset file

  If you don't know the asset ID, you can try to issue more bitmarks by providing the same asset file. Because the asset file is loaded, the SDK will handle the asset upload again. Thus issuing more bitmarks by asset ID is recommended for its efficiency.

  ```javascript
  async function issueMoreByAssetFile() {
    let asset = new Asset();
    await asset.loadFile('./READEME.md', 'public');
    await account.issue('', 100);
  }
  ```

  Since the asset is already registered in the blockchain, its `name`, `metadata` and `accessibility` can’t be changed. If you try to reset any of them to different values, an error will occur.

  ```javascript
  async function issueMoreMyTutorial() {
    let asset = new Asset()
      .setName('Bitmark SDK tutorial (2)')
      .setMetadata({
        author: 'bitmark little helpers'
      });
    await asset.loadFile('./README.md', 'private');
    await account.issue(asset, 100);
  }

  try {
    issueMyTutorial();
  } catch (err) {
    // ERROR 2002 (Asset Already Registered) will be thrown
  }
  ```

## Issue more than 100 bitmarks at a time
```javascript
```
