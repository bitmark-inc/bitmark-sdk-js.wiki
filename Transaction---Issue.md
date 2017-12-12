## `account.issue`

### Parameters
- `asset` (required): `bitmarkSDK.Asset` or asset ID
- `quantity` (required): the number of bitmarks to be issued

### Response
An array of issuance records.

#### Object Data Members

_issue_
  - `owner`: the account number representing of the account issuing the bitmark
  - `signature`: signed hash for the issuance record
  - `asset`: asset ID
  - `nonce`: counter value that distinguishes between different issuances for the same asset value
  - `id`: bitmark ID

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
The quantity limit for issue function is 100. To issue more at once:

```javascript
while (issues.length < requiredAmount) {
   issues.push(await account.issue())
}
```
