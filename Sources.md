## The Sources Object

``` swift
public struct Source: Codable {
	/// Unique identifier for the object
	public var id: String?

	/// String representing the object’s type. Objects of the same type share the same value
	public var object				= "source"

	/// Amount associated with the source. This is the amount for which the source will be chargeable once ready. Required for single_use sources.
	public var amount: Int?

	/// The client secret of the source. Used for client-side retrieval using a publishable key.
	public var client_secret: String?

	/// Information related to the code verification flow. Present if the source is authenticated by a verification code (flow is code_verification).
	public var code_verification: SourceCodeVerification?

	/// Time at which the object was created. Measured in seconds since the Unix epoch.
	public var created: Int?

	/// Three-letter ISO code for the currency associated with the source. This is the currency for which the source will be chargeable once ready. Required for single_use sources
	public var currency: String?

	/// The authentication flow of the source. flow is one of redirect, receiver, code_verification, none.
	public var flow: sourceFlow?

	/// Has the value true if the object exists in live mode or the value false if the object exists in test mode.
	public var livemode: Bool?

	/// Set of key-value pairs that you can attach to an object. This can be useful for storing additional information about the object in a structured format.
	public var metadata: [String: String]?

	/// Information about the owner of the payment instrument that may be used or required by particular source types
	public var owner: SourceOwner?

	/// Information related to the receiver flow. Present if the source is a receiver (flow is receiver).
	public var receiver: SourceReceiver?

	/// Information related to the redirect flow. Present if the source is authenticated by a redirect (flow is redirect).
	public var redirect: SourceRedirect?

	/// Extra information about a source. This will appear on your customer’s statement every time you charge the source
	public var statement_descriptor: String?

	/// The status of the source, one of canceled, chargeable, consumed, failed, or pending. Only chargeable sources can be used to create a charge
	public var status: sourceStatus?

	/// The type of the source. The type is a payment method, one of ach_credit_transfer, ach_debit, alipay, bancontact, bitcoin, card, eps, giropay, ideal, multibanco, p24, sepa_debit, sofort, or three_d_secure. An additional hash is included on the source with a name matching this value. It contains additional information specific to the payment method used
	public var type: sourcePaymentMethod?

	/// Either reusable or single_use. Whether this source should be reusable or not. Some source types may or may not be reusable by construction, while other may leave the option at creation. If an incompatible value is passed, an error will be returned.
	public var usage: sourceUsage?

}

```

### Enums specific to Sources

``` swift
public enum sourceFlow: String, Codable {
	case redirect, receiver, code_verification, none
}
public enum sourcePaymentMethod: String, Codable {
	case ach_credit_transfer, ach_debit, alipay, bancontact, bitcoin, card, eps, giropay, ideal, multibanco, p24, sepa_debit, sofort, three_d_secure
}
public enum sourceStatus: String, Codable {
	case canceled, chargeable, consumed, failed, pending
}
public enum sourceVerificationStatus: String, Codable {
	case pending, succeeded, failed
}
public enum sourceRedirectStatus: String, Codable {
	case pending, succeeded, not_required, failed
}
public enum sourceUsage: String, Codable {
	case reusable, single_use
}
```

### SourceCodeVerification

``` swift
public struct SourceCodeVerification: Codable {
	/// The number of attempts remaining to authenticate the source object with a verification code.
	public var attempts_remaining: Int?

	/// The status of the code verification, either pending (awaiting verification, attempts_remaining should be greater than 0), succeeded (successful verification) or failed (failed verification, cannot be verified anymore as attempts_remaining should be 0).
	public var status: sourceVerificationStatus?

}
```

### SourceOwner

``` swift
/// Information about the owner of the payment instrument that may be used or required by particular source types
public struct SourceOwner: Codable {

	/// Owner’s address.
	public var address: GenericAddress?

	/// Owner’s email address.
	public var email: String?

	/// Owner’s full name.
	public var name: String?

	/// Owner’s phone number (including extension).
	public var phone: String?

	/// Verified owner’s address. Verified values are verified or provided by the payment method directly (and if supported) at the time of authorization or settlement. They cannot be set or mutated..
	public var verified_address: GenericAddress?

	/// Verified owner’s email address. Verified values are verified or provided by the payment method directly (and if supported) at the time of authorization or settlement. They cannot be set or mutated.
	public var verified_email: String?

	/// Verified owner’s full name. Verified values are verified or provided by the payment method directly (and if supported) at the time of authorization or settlement. They cannot be set or mutated.
	public var verified_name: String?

	/// Verified owner’s phone number (including extension). Verified values are verified or provided by the payment method directly (and if supported) at the time of authorization or settlement. They cannot be set or mutated.
	public var verified_phone: String?

}
```

### SourceReceiver

``` swift
/// Information related to the receiver flow. Present if the source is a receiver (flow is receiver).
public struct SourceReceiver: Codable {

	/// The address of the receiver source. This is the value that should be communicated to the customer to send their funds to.
	public var address: String?

	/// The total amount that was charged by you. The amount charged is expressed in the source’s currency.
	public var amount_charged: Int?

	/// The total amount received by the receiver source. amount_received = amount_returned + amount_charged is true at all time. The amount received is expressed in the source’s currency.
	public var amount_received: Int?

	/// The total amount that was returned to the customer. The amount returned is expressed in the source’s currency.
	public var amount_returned: Int?

}
```

### SourceRedirect

``` swift
/// Information related to the redirect flow. Present if the source is authenticated by a redirect (flow is redirect).
public struct SourceRedirect: Codable {

	/// The failure reason for the redirect, either user_abort (the customer aborted or dropped out of the redirect flow), declined (the authentication failed or the transaction was declined), or processing_error (the redirect failed due to a technical error). Present only if the redirect status is failed.
	public var failure_reason: String?

	/// The URL you provide to redirect the customer to after they authenticated their payment.
	public var return_url: String?

	///The status of the redirect, either pending (ready to be used by your customer to authenticate the transaction), succeeded (succesful authentication, cannot be reused) or not_required (redirect should not be used) or failed (failed authentication, cannot be reused).
	public var status: sourceRedirectStatus?

	/// The URL provided to you to redirect a customer to as part of a redirect authentication flow.
	public var url: String?

}
```

