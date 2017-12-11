## Transfer a bitmark

### Parameters
- `bitmarkId` (required): bitmark ID
- `accountNumber` (required): the account number representing of the account receiving the bitmark

### Response
An array of issuance records.

#### Object Data Members
- `owner`: the account number representing of the account receiving the bitmark
- `signature`: signed hash for the transfer record
- `link`: ???
- `id`: transaction ID

#### Example
```javascript
{
  transfer: {
    owner: 'eZpG6Wi9SQvpDatEP7QGrx6nvzwd6s6R8DgMKgDbDY1R5bjzb9',
    signature: 'abb707263e20109e76186dbdf37e6e8d8d84769f05c41d2fc37d161dfda1d31b1c402639470fa982480149602b7a821aa9a99484e54f46e1e514be5f943a030a',
    link: 'eb29b6d49f017d616de92581a77898843e3645e05261ed11f8f4ba0fb053d6ba',
    id: '91ee191de0ecd6ddb1ece5e6ad9f2b300a85a01649df279a66595973d0681e5e'
  }
}
```