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