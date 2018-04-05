# Customers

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
