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