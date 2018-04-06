Customer objects allow you to perform recurring charges, and to track multiple charges, that are associated with the same customer. The API allows you to create, delete, and update your customers. You can retrieve individual customers as well as a list of all your customers.

## List all customers

Returns a list of your customers. The customers are returned sorted by creation date, with the most recent customers appearing first.

``` swift
let list = try Stripe.customerList()
```

The struct returned has the following definition, which echoes the respose from Stripe:

``` swift
public struct CustomerList: Codable {
	public var object				= "list"
	public var url					= "/v1/customers"
	public var has_more				= false
	public var data:				[Customer]?
}
```

The array of `Customer` is found in the `data` property. 

There are 4 parameters that the `customerList` will optionally accept:

- **limit:** Int, default 10. A limit on the number of objects to be returned. Limit can range between 1 and 100.
- **email:** A filter on the list based on the customer’s email field.
- **ending_before:** A cursor for use in pagination. `ending_before` is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, starting with `obj_bar`, your subsequent call can include `ending_before=obj_bar` in order to fetch the previous page of the list.
- **starting_after:** A cursor for use in pagination. `starting_after` is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, ending with `obj_foo`, your subsequent call can include `starting_after=obj_foo` in order to fetch the next page of the list.

For example, if you wish to find your users that have been registered with the email address `joe@mailinator.com ` you would invoke as follows:

``` swift
let list = try Stripe.customerList(email: "joe@mailinator.com")
```


## Create a new customer

To create a new customer in Stripe:

``` swift
var customer = Stripe.Customer()
customer.email = "me@example.com"

let customerObject = try Stripe.customerCreate(customer)

```

Returns a `Customer` object if the call succeeded. The returned object will have information about subscriptions, discount, and payment sources, if that information has been provided. If an invoice payment is due and a source is not provided, the call will return an error. If a non-existent plan or a non-existent or expired coupon is provided, the call will return an error.

If a source has been attached to the customer, the returned customer object will have a default_source attribute, which is an ID that can be expanded into the full source details when retrieving the customer

## Retrieve a customer

Retrieves the details of an existing customer. You need only supply the unique customer identifier that was returned upon customer creation.

``` swift
let id = "cus_CbiUc5zkCs94am"
let customer = try Stripe.customerGet(id)
```

Returns a `Customer` object if a valid identifier was provided. When requesting the ID of a customer that has been deleted, a subset of the customer’s information will be returned, including a deleted property, which will be true.

## Update a customer

Updates the specified customer by setting the values of the parameters passed. Any parameters not provided will be left unchanged.

``` swift
var customer = Stripe.Customer()
customer.description = "Hello, World!"
var customerObject = try Stripe.customerCreate(customer)

customerObject.description = "Think global, act local."
let customerObject = try Stripe.customerUpdate(customerObject)

```

## Delete a customer

Permanently deletes a customer. It cannot be undone. Also immediately cancels any active subscriptions on the customer.

``` swift
let idcheck = try Stripe.customerDelete(id)
```

If successful, the string returned is the id supplied.


## The Customer Object

``` swift
public struct Customer: Codable {

	///	Unique identifier for the object.
	public var id = ""

	///	String representing the object’s type. Objects of the same type share the same value.
	public var object = "customer"

	///	Current balance, if any, being stored on the customer’s account. If negative, the customer has credit to apply to the next invoice. If positive, the customer has an amount owed that will be added to the next invoice. The balance does not refer to any unpaid invoices; it solely takes into account amounts that have yet to be successfully applied to any invoice. This balance is only taken into account for recurring billing purposes (i.e., subscriptions, invoices, invoice items).
	public var account_balance = 0

	///	The customer’s VAT identification number.
	public var business_vat_id: String?

	///	Time at which the object was created. Measured in seconds since the Unix epoch.
	public var created = 0 // timestamp

	///	Three-letter ISO code for the currency the customer can be charged in for recurring billing purposes.
	public var currency: String?

	/// ID of the default source attached to this customer.
	public var default_source: String?

	/// Whether or not the latest charge for the customer’s latest invoice has failed.
	public var delinquent = false

	///	An arbitrary string attached to the object. Often useful for displaying to users.
	public var description: String?

	///	Describes the current discount active on the customer, if there is one.
	public var discount: Discount?

	///	The customer’s email address.
	public var email: String?

	///	Flag indicating whether the object exists in live mode or test mode.
	public var livemode: Bool?

	///	Set of key/value pairs that you can attach to an object. It can be useful for storing additional information about the object in a structured format.
	public var metadata: [String:String]?

	///	Shipping information associated with the customer.
	public var shipping: ShippingAddress?

	/// The customer’s payment sources, if any.
	public var sources: SourcesList?

	/// The customer’s current subscriptions, if any.
	public var subscriptions: SubscriptionsList?

}
```

### SourceList

``` swift
public struct SourcesList: Codable {
	public var object = "list"
	public var data: [Source]?
	public var has_more: Bool?
	public var url: String?
	public var total_count: Int?
}
```

### SubscriptionList

``` swift
public struct SubscriptionsList: Codable {
	public var object = "list"
	public var data: [Subscription]?
	public var has_more: Bool?
	public var url: String?
	public var total_count: Int?
}
```