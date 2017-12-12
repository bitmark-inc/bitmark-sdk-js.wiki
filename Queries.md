## `account.getBitmarks`

### Parameters
- `asset_id` (string, optional): filters bitmarks for those issued for a specific asset.
- `issuer` (string, optional): filters bitmarks for those issued by the account
- `owner_sent` (boolean, default=false, optional): includes bitmarks which are sent from this account
- `asset ` (boolean, default=false, optional): includes bitmarks' corresponding asset records
- `pending ` (boolean, default=false, optional): whether to take pending transactions into account
- `to` (string, optional): either _earlier_ or _later_, determines the returned bitmarks are changed earlier or later than the bitmark record with the offset specified by the parameter `at`
- `at` (number, optional): offset from which the bitmarks are returned
- `limit` (number, optional, maximum=100): limit the number of bitmarks returned


### Response
An array of bitmark records.

#### Object Data Members
- `head_id`: latest transaction ID
- `owner`: the account number of the owner
- `asset_id`: asset ID
- `id`: bitmark ID
- `issuer`: the account number of the issuer
- `issued_at`: issue time
- `head`: the status of the latest transaction
- `status`: either `pending` or `confirmed`
- `block_number`: recorded in which block
- `offset`: record offset
- `created_at`: create time
- `confirmed_at`: confirm time

![bitmark record](https://raw.githubusercontent.com/bitmark-inc/bitmark-core-doc/master/bitmark.png)

## Include unconfirmed bitmarks

By default, unconfirmed bitmarks are not returned. To get newly issued or transferred bitmark records, set `pending` as true:

```javascript
account.getBitmarks({
  pending: true
})
```

An example of an unconfirmed bitmark after issuing:
```json
{
  "head_id": "6c632ec7a567941b7391ebbca05b89af3f6d38e6e211ad3b4de2b77984e6e02b",
  "owner": "f9eYfz8Wci2PjHkbbSnAg36fLWEm9Er9pLccWsh7mJHrsqG7dU",
  "asset_id": "b66dea122c660bd0c4693e327ad8fa4b75b867438044cdebe67409d208ccc5d08474acffc3ccc89b993e693a0b16d478767d55cf450f492c174e6212ef5eb38f",
  "id": "6c632ec7a567941b7391ebbca05b89af3f6d38e6e211ad3b4de2b77984e6e02b",
  "issuer": "f9eYfz8Wci2PjHkbbSnAg36fLWEm9Er9pLccWsh7mJHrsqG7dU",
  "issued_at": null,
  "head": "head",
  "status": "pending",
  "block_number": 0,
  "offset": 183499,
  "created_at": null,
  "confirmed_at": null
}
```

Because the transaction is not confirmed yet, `issued_at`, `created_at` and `confirmed_at` are all null, `block_number` is 0, and `status` is pending.

To explain the meaning of bitmark record more clearly, the following examples will ignore some fields and use aliases to describe accounts and assets.

1. a newly issued bitmark (unconfirmed)

  * `pending` = false

    ```
    null
    ```

  * `pending` = true

    ```json
    {
      "head_id": "bitmark_001",
      "owner": "alice",
      "asset_id": "asset_001",
      "id": "bitmark_001",
      "issuer": "alice",
      "head": "head",
      "status": "confirmed",
      "offset": 183594
    }
    ```

2. a newly issued bitmark (confirmed)

  * the bitmark record is fixed and irrelevant to `pending`

    ```json
    {
      "head_id": "bitmark_001",
      "owner": "alice",
      "asset_id": "asset_001",
      "id": "bitmark_001",
      "issuer": "alice",
      "head": "head",
      "status": "confirmed",
      "offset": 183594
    }
    ```

3. a newly transferred bitmark (unconfirmed)

  * `pending` = false

    ```json
    {
      "head_id": "bitmark_001",
      "owner": "bob",
      "asset_id": "asset_001",
      "id": "bitmark_001",
      "issuer": "alice",
      "head": "moved",
      "status": "pending",
      "offset": 183594
    }
    ```

  * `pending` = true

    ```json
    {
      "head_id": "bitmark_001",
      "owner": "alice",
      "asset_id": "asset_001",
      "id": "bitmark_001",
      "issuer": "alice",
      "head": "head",
      "status": "confirmed",
      "offset": 183594
    }
    ```
    
4. a newly transferred bitmark (confirmed)

  * the bitmark record is fixed and irrelevant to `pending`

    ```json
    {
      "head_id": "bitmark_001",
      "owner": "alice",
      "asset_id": "asset_001",
      "id": "bitmark_001",
      "issuer": "alice",
      "head": "head",
      "status": "confirmed",
      "offset": 183594
    }
    ```