# Withdrawals

Different endpoints to withdraw funds from your account and manage withdrawal settings. All response examples are in 
json and the response container as described in [home](home) is not included.

## Check Withdrawal Address

Validate and check reuse of a Bitcoin address.

Request: `POST <server-url>/withdraw/check-address`

needsToken: false

### Parameters

- address: String - Bitcoin address to check

#### Response

- result: Boolean - If the address has been used before

#### Example

```json
true
```

### Potential Errors

- Could not parse json to a CheckWithdrawalAddressReuseRequest

## Queue Withdrawal

Queue an onChain withdrawal for a user.

Request: `POST <server-url>/withdraw/queue`

needsToken: true

### Parameters

- amount: Number - Number of satoshis to withdraw - should be the user's current sats balance
- address: String - Bitcoin address to check

### Response

- result: Boolean - true if successful, false if successful but reduced to $2999 for compliance

#### Example

```json
true
```

### Potential Errors

- Could not parse json to a QueueWithdrawalRequest
- Invalid bitcoin address
- User has $balance sats, cannot withdraw more than that
- User has $balance sats, must withdraw exactly that
- Request to withdraw $amount sats, is below the minimum $MIN_WITHDRAWAL sats
- Address must be a mainnet address, got $network

## Withdrawal History

Get a list of historic withdrawals of the current user.

Path: GET `/users/withdrawal-history`

needsToken: true

#### Parameters

None

#### Response

- result: Array[UserWithdrawal]

UserWithdrawal:

- id: Number
- date: Number
- address: String
- amount: Number - in satoshis
- txId: String - empty if queued
- confirmations: Number - Optional
- activityType: String - always Withdrawal

##### Example

```json
[
  {
    "id": 1,
    "date": 1643748712,
    "address": "bc1q48t2wq27gturlm5syjy8ah2qqv0yflrm3hwmms",
    "amount": 100000,
    "txId": "84db03d5b4640ee253035861a6334d97672555c42cd0164b5ba5ac1e50320097",
    "confirmations": 42,
    "activityType": "Withdrawal"
  }
]
```
