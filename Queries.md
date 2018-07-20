## Bitmark Object

### Data Members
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

## `API.getBitmarks`

### Parameters
- `asset_id` (string, optional): filters bitmarks for those issued for a specific asset.
- `issuer` (string, optional): filters bitmarks for those issued by the account
- `owner` (string, optional): filters bitmarks for those currently owned by the account
- `owner_sent` (boolean, default=false, optional): includes bitmarks which are sent from this account
- `asset ` (boolean, default=false, optional): includes bitmarks' corresponding asset records
- `pending ` (boolean, default=false, optional): whether to take pending transactions into account
- `to` (string, optional): either _earlier_ or _later_, determines the returned bitmarks are changed earlier or later than the bitmark record with the offset specified by the parameter `at`
- `at` (number, optional): offset from which the bitmarks are returned
- `limit` (number, optional, maximum=100): limit the number of bitmarks returned


### Response
An array of bitmark records.

## `API.getBitmarks`

### Parameters
- `provenance` (boolean, default=false, optional): includes the bitmark's provenance
- `asset ` (boolean, default=false, optional): includes bitmarks' corresponding asset records
- `pending ` (boolean, default=false, optional): whether to take pending transactions into account


### Response
A bitmark record

## Include unconfirmed bitmarks

By default, unconfirmed bitmarks are not returned. To get newly issued or transferred bitmark records, set `pending` as true:

```javascript
var bitmarks = account.getBitmarks({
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

To help you understand the meaning of a bitmark record more clearly, we'll assume Alice first issues a bitmark and then transfer it to Bob.

![bitmark record](https://raw.githubusercontent.com/bitmark-inc/bitmark-core-doc/master/bitmark.png)

In the following example records, some fields are not shown for simplicity, and aliases are used to describe accounts and assets for simplicity.

1. Alice issues a bitmark, and the transaction is not confirmed yet

  * `pending` = false

    ```
    null
    ```

  * `pending` = true

    ```json
    {
      "id": "tx_001",
      "head_id": "tx_001",
      "issuer": "alice",
      "owner": "alice",
      "head": "head",
      "status": "pending",
      "block_number": 0,
      "offset": 2
    }
    ```

    A bitmark is defined as a digitally signed chain consisting of a single Issue Record
and one or more Transfer Records. We use the ID of the first transaction, i.e. issue transaction, as the ID of an bitmark. Besides, `head_id` points to the latest transaction ID inside a bitmark, so `id` and `head_id` are both `tx_001` now.

2. The issue transaction is confirmed

  * the bitmark record is fixed and irrelevant to `pending`

    ```json
    {
      "id": "tx_001",
      "head_id": "tx_001",
      "issuer": "alice",
      "owner": "alice",
      "head": "head",
      "status": "confirmed",
      "block_number": 13,
      "offset": 3
    }
    ```

3. Alice transfers the bitmark to Bob, but the transaction is not confirmed yet

  * `pending` = false

    ```json
    {
      "id": "tx_001",
      "head_id": "tx_001",
      "issuer": "alice",
      "owner": "alice",
      "head": "head",
      "status": "confirmed",
      "offset": 3
    }
    ```

  * `pending` = true

    ```json
    {
      "id": "tx_001",
      "head_id": "tx_002",
      "issuer": "alice",
      "owner": "bob",
      "head": "moved",
      "status": "pending",
      "offset": 5
    }
    ```

    The latest transaction becomes the transfer transaction, so `head_id` is changed to `tx_002`.

4. The transfer transaction is confirmed

  * the bitmark record is fixed and irrelevant to `pending`

    ```json
    {
      "id": "tx_001",
      "head_id": "tx_002",
      "issuer": "alice",
      "owner": "bob",
      "head": "head",
      "status": "confirmed",
      "offset": 7
    }
    ```

If you observe `offset`, you'll find its value is changed when there is a state change (a new transaction is formed, a pending transaction is confirmed). The offset value is useful when you have a local database storing bitmark information and want to refresh it regularly. For example, the current `offset` is 7,

```javascript
var bitmarks = account.getBitmarks({
  pending: true,
  to: 'later',
  at: 7
})
``` 

which be an empty list until there are new transactions.
