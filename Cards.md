# Cards

You can store multiple cards on a customer in order to charge the customer later. You can also store multiple debit cards on a recipient in order to transfer to those cards later.

## Creating a card

When you create a new credit card, you must specify a customer or recipient on which to create it.

If the card's owner has no default card, then the new card will become the default. However, if the owner already has a default, then it will not change. To change the default, you should either update the customer to have a new `default_source`, or update the recipient to have a new `default_card`.

``` swift
var card = Stripe.Card()
card.exp_month = 12
card.exp_year = 2030
card.number = "4242424242424242"
card.cvc = "123"
card.currency = "cad"
let c = try Stripe.cardCreate(customer: customerid, card: card)
```

The response is the fully populated `card` object.

## Retrieve a card

The `Stripe.cardGet` method lets you retrieve details about a specific card stored on the customer.

``` swift
let getCard = try Stripe.cardGet(cardid, customer: customer.id)
```

A `card` object is returned.

## Update a card

If you need to update only some card details, like the billing address or expiration date, you can do so without having to re-enter the full card details. Also, Stripe works directly with card networks so that your customers can continue using your service without interruption.

When you update a card, Stripe will automatically validate the card.

Only `address_city`, `address_country`, `address_line1`, `address_line2`, `address_state`, `address_zip`, `exp_month`, `exp_year`, `metadata`, and `name` (The cardholder name).

``` swift
// create card
var card = Stripe.Card()
card.exp_month = 12
card.exp_year = 2030
card.number = "4242424242424242"
card.cvc = "123"
card.currency = "cad"
var c = try Stripe.cardCreate(customer: customer.id, card: card)

// update card
c.exp_month = 12
c.exp_year = 2031
c.name = "Joe Smith"
let c1 = try Stripe.cardUpdate(customer: customer.id, card: c)
```

## Delete a card

Permanently deletes a card. It cannot be undone.

``` swift
let idcheck = try Stripe.cardDelete(card.id, customer: customer.id)
```

If successful, the string returned is the id supplied.
