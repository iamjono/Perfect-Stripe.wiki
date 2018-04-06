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

## The BalanceTransaction Object

``` swift
public struct BalanceTransaction: Codable {

	/// Unique identifier for the object
	public var id:				String

	/// Gross amount of the transaction, in cents
	public var amount:			Int

	/// Timestamp. The date the transaction’s net funds will become available in the Stripe balance
	public var available_on:	Int

	/// Timestamp. The date the transaction’s net funds will become available in the Stripe balance
	public var created:			Int

	/// Three-letter ISO currency code, in lowercase. Must be a supported currency
	public var currency:		String

	/// An arbitrary string attached to the object. Often useful for displaying to users
	public var description:		String?

	/// Fees (in cents) paid for this transaction
	public var fee:				Int

	/// Detailed breakdown of fees (in cents) paid for this transaction
	public var fee_details:		[FeeDetail]?

	/// Net amount of the transaction, in cents
	public var net:				Int

	/// The Stripe object this transaction is related to. Expandable
	public var source:			String

	/// If the transaction’s net funds are available in the Stripe balance yet. Either available or pending
	public var status: 			Stripe.TransactionStatus	= .pending

	/// Transaction type: adjustment, application_fee, application_fee_refund, charge, payment, payment_failure_refund, payment_refund, refund, transfer, transfer_cancel, transfer_failure, transfer_refund, or validation
	public var type: 			Stripe.TransactionType = .charge

}
```

### FeeDetail

``` swift
public struct FeeDetail: Codable {
	/// Amount of the fee, in cents
	public var amount: Int?

	/// application
	public var application: String?

	/// Three-letter ISO currency code, in lowercase. Must be a supported currency
	public var currency: String?

	/// An arbitrary string attached to the object. Often useful for displaying to users
	public var description: String?

	/// Type of the fee, one of: application_fee, stripe_fee or tax
	public var type: Stripe.FeeType	= .stripe_fee
}
```

### SourcesType

``` swift
public struct SourcesType: Codable {
	public var card: Int?
	public var bank_account: Int?
	public var bitcoin_receiver: Int?
}
```