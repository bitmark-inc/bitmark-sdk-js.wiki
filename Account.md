## Set up

```javascript
var Account = bitmarkSDK.Account;
```

## Create an account

### Parameters
- `network` (optional, default='testnet'): either _testnet_ or _livenet_
- `version` (optional, default=1): the currently supported version is _1_

```javascript
var account = new Account('livenet', 1);
```

## Export an account

We provide two formats for exporting an account: **seed** and **recovery phrase**, both of which store all the information needed to recover a Bitmark account.

The **seed** is designed for services which act as custodians of Bitmark accounts. By mapping user ID and bitmark account seed, you can manage bitmarks and assets on behalf of your application users. **Make sure seeds are stored in a secure way.**

The **recovery phrase**, which consists of 24 mnemonic words, is designed for individuals to backup their accounts. The recovery phrase should be handed over to the user after the account is created.

- to seed
```javascript
var seed = new Account().getSeed();
```

- to recovery phrase
```javascript
var recoveryPhrase = new Account().getRecoveryPhrase();
```

## Import an account

- via seed
```javascript
var seed = '5XEECttxvRBzxzAmuV4oh6T1FcQu4mBg8eWd9wKbf8hweXsfwtJ8sfH';
var account = Account.fromSeed(seed);
```

- to recovery phrase
```javascript
var phrase = 'accident olympic rocket country outside tennis armor master glow regret lawsuit mechanic judge ride believe penalty dentist render excuse funny bike decline camp sell'
var account = Account.fromRecoveryPhrase(phrase);
```

## Get the account number

The account number serves as a pseudonymous identifier within the Bitmark blockchain. It's mostly used in specifying the receiver of an transfer transaction or querying transaction records. 

```javascript
var acctNo = account.getAccountNumber().toString();
```