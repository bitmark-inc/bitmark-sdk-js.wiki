## Issue bitmarks

### Parameters
- `asset` (required): `bitmarkSDK.Asset` or asset ID
- `quantity` (required): the number of bitmarks to be issued

### Response
An array of issue records.
```json
{
}
```

## Issue bitmarks for the first time

```javascript
// create the asset and describe it
let asset = new Asset()
  .setName('Trouble is a friend - guitar cover')
  .setMetadata({source: 'youtube'});

// load the asset file
await asset.loadFile('READEME.md', 'public');

// issue 10 bitmarks for the asset
var issues = await account.issue(assetId, 10);
```

## Issue more bitmarks

- via asset ID [recommended]
  ```javascript
  var assetId = 'b66dea122c660bd0c4693e327ad8fa4b75b867438044cdebe67409d208ccc5d08474acffc3ccc89b993e693a0b16d478767d55cf450f492c174e6212ef5eb38f';
  var issues = await account.issue(assetId, 10);
  ```

- via asset file

  If you don't know the asset ID, you can try to issue more bitmarks by providing the same asset file.

  ```javascript
  let asset = new Asset();
  asset.loadFile('READEME.md', 'public');
  account.issue('', 10).then(...);
  ```

  Since the asset is already registered in the blockchain, its `name`, `metadata` and `accessibility` can’t be changed. If you try to reset name or metadata to different values, an error will occur.

  ```javascript
  var asset = new Asset()
    .setName("test file (2)")
    .setMetadata({'author': 'Brian'});
  asset.loadFromPath('alice_work_1.jpg', 'public').then(...);

  alice.issue(asset, 10)
    .then(...)
    .catch(
      // ERROR 2002 (Asset Already Registered) will be thrown
    );
  ```

## Issue more than 100 bitmarks at a time

## Transfer a bitmark
