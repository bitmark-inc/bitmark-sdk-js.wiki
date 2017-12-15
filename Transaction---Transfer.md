## `account.transfer`

### Parameters
- `bitmarkId` (required): bitmark ID
- `accountNumber` (required): the account number representing of the account receiving the bitmark

### Response

#### _transfer_

- `owner`: the account number representing of the account receiving the bitmark
- `signature`: signed hash for the transfer record
- `link`: previous transaction ID
- `id`: transaction ID
