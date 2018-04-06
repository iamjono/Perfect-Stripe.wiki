## Create a charge

To charge a credit card or other payment source, you create a Charge object. 

``` swift
var charge = Stripe.Charge()
charge.amount = 100
charge.currency = "CAD"
charge.customer = customer.id

let chargeResponse = try Stripe.chargeCreate(charge, sourceid: card.id)
```

If your API key is in test mode, the supplied payment source (e.g., card) won't actually be charged, although everything else will occur as if in live mode. (Stripe assumes that the charge would have completed successfully).

## Retrieve a charge

Retrieves the details of a charge that has previously been created. Supply the unique charge ID that was returned from your previous request, and Stripe will return the corresponding charge information.

``` swift
let charge = try Stripe.chargeGet(chargeid, customer: customer.id)
```


## Update a charge

Updates the specified charge by setting the values of the parameters passed. Any parameters not provided will be left unchanged.
This request accepts only the `customer`, `description`, `fraud_details`, `metadata`, `receipt_email`, and `shipping` arguments.

``` swift
// create charge
var charge = Stripe.Charge()
charge.amount = 100
charge.currency = "CAD"
charge.customer = customer.id

var chargeResponse = try Stripe.chargeCreate(charge, sourceid: c.id)

// update the description
chargeResponse.description = "TEST123"

// now, update the charge
let chargeResponseUpdated = try Stripe.chargeUpdate(chargeResponse)
```


## Capture a charge

Capture the payment of an existing, uncaptured, charge. This is the second half of the two-step payment flow, where first you created a charge with the capture option set to false.

Uncaptured payments expire exactly seven days after they are created. If they are not captured by that point in time, they will be marked as refunded and will no longer be capturable.

``` swift
// create charge
var charge = Stripe.Charge()
charge.amount = 100
charge.currency = "CAD"
charge.captured = false  // Note: "captured" set as false
charge.customer = customer.id

let chargeResponse = try Stripe.chargeCreate(charge, sourceid: c.id)

// Now, capture.
let chargeResponseCaptured = try Stripe.chargeCapture(chargeResponse)
```

Note that if the charge has already been captured, an error will be thrown.

## List charges

Returns a list of charges you’ve previously created. The charges are returned in sorted order, with the most recent charges appearing first.

``` swift
let chargeList = try Stripe.chargeList(limit: 12, customer: customer.id, source: .all)
```

Valid arguments for the list function method are:

- **limit:** A limit on the number of objects to be returned. Limit can range between 1 and 100, and the default is 10.
- **customer:** Only return charges for the customer specified by this customer ID.
- **ending_before:** A cursor for use in pagination. ending_before is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, starting with obj_bar, your subsequent call can include ending_before=obj_bar in order to fetch the previous page of the list.
- **starting_after:** A cursor for use in pagination. starting_after is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, ending with obj_foo, your subsequent call can include starting_after=obj_foo in order to fetch the next page of the list.
- **transfer_group:** Only return charges for this transfer group.
- **source:** A filter on the list, based on the source of the charge.

The `ChargesList` object is returned, with the list of charges encapsulated as a `Charge` array in the `data` property. If there are more results the `has_more` property will be `true`.

## The Charge Object

``` swift
public struct Charge: Codable {

	/// Unique identifier for the object
	public var id: String?

	/// A positive integer in the smallest currency unit (e.g., 100 cents to charge $1.00 or 100 to charge ¥100, a 0-decimal currency) representing how much to charge. The minimum amount is $0.50 US or equivalent in charge currency.
	public var amount: Int?

	/// Amount in cents refunded (can be less than the amount attribute on the charge if a partial refund was issued).
	public var amount_refunded: Int?

	/// ID of the Connect application that created the charge
	public var application: String?

	/// The application fee (if any) for the charge. See the Connect documentation for details
	public var application_fee: Int?

	/// ID of the balance transaction that describes the impact of this charge on your account balance (not including refunds or disputes).
	public var balance_transaction: String?

	/// If the charge was created without capturing, this boolean represents whether or not it is still uncaptured or has since been captured
	public var captured: Bool?

	/// Time at which the object was created. Measured in seconds since the Unix epoch
	public var created: Int?

	/// Three-letter ISO currency code, in lowercase. Must be a supported currency
	public var currency: String?

	/// ID of the customer this charge is for if one exists.
	public var customer: String?

	/// An arbitrary string attached to the object. Often useful for displaying to users
	public var description: String?

	/// The account (if any) the charge was made on behalf of, with an automatic transfer. See the Connect documentation for details
	public var destination: ChargeDestination?

	/// Details about the dispute if the charge has been disputed
	public var dispute: String?

	/// Error code explaining reason for charge failure if available (see the errors section for a list of codes).
	public var failure_code: ErrorCode?

	/// Message to user further explaining reason for charge failure if available.
	public var failure_message: String?

	/// Hash with information on fraud assessments for the charge. Assessments reported by you have the key user_report and, if set, possible values of safe and fraudulent. Assessments from Stripe have the key stripe_report and, if set, the value fraudulent.
	public var fraud_details: [String: String]?

	/// ID of the invoice this charge is for if one exists.
	public var invoice: String?

	/// Flag indicating whether the object exists in live mode or test mode.
	public var livemode: Bool?

	/// Set of key/value pairs that you can attach to an object. It can be useful for storing additional information about the object in a structured format.
	public var metadata: [String: String]?

	/// The account (if any) the charge was made on behalf of without triggering an automatic transfer. See the Connect documentation for details.
	public var on_behalf_of: String?

	/// ID of the order this charge is for if one exists.
	public var order: String?

	/// Details about whether or not the payment was accepted, and why. See understanding declines for details.
	public var outcome: ChargeOutcome?

	/// true if the charge succeeded, or was successfully authorized for later capture.
	public var paid: Bool?

	/// This is the email address that the receipt for this charge was sent to.
	public var receipt_email: String?

	/// This is the transaction number that appears on email receipts sent for this charge.
	public var receipt_number: String?

	/// Whether or not the charge has been fully refunded. If the charge is only partially refunded, this attribute will still be false.
	public var refunded: Bool?

	/// A list of refunds that have been applied to the charge.
	public var refunds: ChargeRefund?

	/// ID of the review associated with this charge if one exists.
	public var review: String?

	/// Shipping information for the charge.
	public var shipping: Shipping?

	/// For most Stripe users, the source of every charge is a credit or debit card. This hash is then the card object describing that card.
	public var source: Source?

	/// The transfer ID which created this charge. Only present if the charge came from another Stripe account. See the Connect documentation for details.
	public var source_transfer: String?

	/// Extra information about a charge. This will appear on your customer’s credit card statement.
	public var statement_descriptor: String?

	/// The status of the payment is either succeeded, pending, or failed.
	public var status: ChargeStatus?

	/// ID of the transfer to the destination account (only applicable if the charge was created using the destination parameter).
	public var transfer: String?

	/// A string that identifies this transaction as part of a group. See the Connect documentation for details.
	public var transfer_group: String?

}
```

### ChargeDestination

``` swift
public class ChargeDestination: Codable {
	// Used only for "Connect" Feature

	///  ID of an existing, connected stripe account
	public var account: String = ""

	/// The amount to transfer to the destination account without creating an Application Fee. Cannot be combined with the application_fee parameter. Must be equal to or lesser than the charge amount
	public var amount: Int = 0
}
```

### ChargeOutcome

``` swift
public struct ChargeOutcome: Codable {

	/// Possible values are approved_by_network, declined_by_network, not_sent_to_network, and reversed_after_approval. The value reversed_after_approval indicates the payment was blocked by Stripe after bank authorization, and may temporarily appear as “pending” on a cardholder’s statement
	public var network_status: ChargeNetworkStatus?

	/// An enumerated value indicating a more detailed explanation of the outcome’s type. See understanding declines for details.
	public var reason: Stripe.ErrorCode?

	/// Stripe’s evaluation of the riskiness of the payment. Possible values for evaluated payments are normal, elevated, highest. For non-card payments, and card-based payments predating the public assignment of risk levels, this field will have the value not_assessed. In the event of an error in the evaluation, this field will have the value unknown.
	public var risk_level: RiskLevel?

	/// The ID of the Radar rule that matched the payment.
	public var rule: String?

	/// A human-readable description of the outcome type and reason, designed for you (the recipient of the payment), not your customer.
	public var seller_message: String?

	/// Possible values are authorized, manual_review, issuer_declined, blocked, and invalid. See understanding declines and Radar reviews for details.
	public var type: ChargeType?
}
```

### ChargeRefund

``` swift
public struct ChargeRefund: Codable {

	/// Array of refunds
	public var data: [ChargeRefundItem] = [ChargeRefundItem]()

	/// True if this list has another page of items after this one that can be fetched
	public var has_more: Bool	= false

	/// The total number of items available. This value is not included by default, but you can request it by specifying ?include[]=total_count
	public var total_count: Int = 0

	/// The URL where this list can be accessed
	public var url: String = ""

}
```

### ChargeRefundItem

``` swift
public struct ChargeRefundItem: Codable {

	/// Unique identifier for the object.
	public var id: String = ""

	/// Amount, in cents.
	public var amount: Int = 0

	/// Balance transaction that describes the impact on your account balance.
	public var balance_transaction: String = ""

	/// ID of the charge that was refunded.
	public var charge: String = ""

	/// Time at which the object was created. Measured in seconds since the Unix epoch.
	public var created: Int = 0

	/// Three-letter ISO currency code, in lowercase. Must be a supported currency.
	public var currency: String = ""

	/// An arbitrary string attached to the object. Often useful for displaying to users.
	public var description: String = ""

	/// Set of key/value pairs that you can attach to an object. It can be useful for storing additional information about the object in a structured format.
	public var metadata:[String: String]?

	/// Reason for the refund. If set, possible values are duplicate, fraudulent, and requested_by_customer.
	public var reason: ChargeRefundReason = .requested_by_customer

	/// This is the transaction number that appears on email receipts sent for this refund.
	public var receipt_number: String = ""

	/// Status of the refund. For credit card refunds, this will always be succeeded. For other types of refunds, it can be pending, succeeded, failed, or cancelled.
	public var status: ChargeRefundStatus = .succeeded

}
```

### ChargeSource

``` swift
public class ChargeSource: Codable {

	/// Two digit number representing the card's expiration month.
	public var exp_month: String = ""

	/// Two or four digit number representing the card's expiration year.
	public var exp_year: String = ""

	/// The card number, as a string without any separators.
	public var number: String = ""

	/// The type of payment source. Should be "card".
	public var object: String = "card"

	/// Card security code. Highly recommended to always include this value, but it's only required for accounts based in European countries.
	public var cvc: String = ""

	public var address_city: String = ""
	public var address_country: String = ""
	public var address_line1: String = ""
	public var address_line2: String = ""

	/// Cardholder's full name
	public var name: String = ""

	public var address_state: String = ""
	public var address_zip: String = ""

}
```