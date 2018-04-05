# Balances
## Get account balance

Retrieves the current account balance, based on the authentication that was used to make the request.

``` swift
let balance = try Stripe.balanceFetch()
```

## Retrieve balance history

Returns a list of transactions that have contributed to the Stripe account balance (e.g., charges, transfers, and so forth). The transactions are returned in sorted order, with the most recent transactions appearing first.

``` swift
let balanceHistory = try Stripe.balanceHistory()
```

The returned result is `[BalanceTransaction]`

## Retrieve a balance transaction

Retrieves the balance transaction with the given ID.

Returns a balance transaction if a valid balance transaction ID was provided.

``` swift 
let balanceTransaction = try Stripe.balanceTransaction(id)
```

The returned result is of type `BalanceTransaction`.
