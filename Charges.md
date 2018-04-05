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

Retrieves the details of a charge that has previously been created. Supply the unique charge ID that was returned from your previous request, and Stripe will return the corresponding charge information. The same information is returned when creating or refunding the charge.


### Update a charge

Updates the specified charge by setting the values of the parameters passed. Any parameters not provided will be left unchanged.
This request accepts only the customer, description, fraud_details, metadata, receipt_email, and shipping arguments.


## Capture a charge

Capture the payment of an existing, uncaptured, charge. This is the second half of the two-step payment flow, where first you created a charge with the capture option set to false.

Uncaptured payments expire exactly seven days after they are created. If they are not captured by that point in time, they will be marked as refunded and will no longer be capturable.

## List charges

Returns a list of charges you’ve previously created. The charges are returned in sorted order, with the most recent charges appearing first.
