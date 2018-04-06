## Error Handling in the Stripe API

The Stripe API methods will throw errors that conform to the same error process used in the [Cdable Request](https://github.com/iamjono/codableRequest) library.

``` swift
public protocol ErrorResponseProtocol: Codable, Error {}

public struct ErrorResponse: ErrorResponseProtocol {
	public var error: ErrorMsg?
}
public struct ErrorMsg: Codable {
	public var message: String?
	public var type: String?
	public var param: String?
	public var code: String?
}
```

To handle request error handling, encapsulate the request in a Swift `do/try/catch` object:

``` swift
do {
	// create customer to charge to
	var customer = Stripe.Customer()
	customer.description = "Hello, World!"
	customer = try Stripe.customerCreate(customer)

	// create charge
	var charge = Stripe.Charge()
	charge.amount = 100
	charge.currency = "CAD"
	charge.customer = customer.id

	// Deliberate fail:
	let _ = try Stripe.chargeCreate(charge)
	
} catch let error as ErrorResponse {
	print("ErrorResponse fail: \(error)")
} catch {
	print("Generic fail: \(error)")
}
```

