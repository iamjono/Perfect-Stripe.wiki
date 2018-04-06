## The Shipping Object

``` swift
public struct Shipping: Codable {

	/// Shipping address
	public var address: ShippingAddress?

	/// The delivery service that shipped a physical product, such as Fedex, UPS, USPS, etc.
	public var carrier = ""

	/// Recipient name.
	public var name = ""

	/// Recipient phone (including extension).
	public var phone = ""

	/// The tracking number for a physical product, obtained from the delivery service. If multiple tracking numbers were generated for this purchase, please separate them with commas.
	public var tracking_number = ""
}


```


### ShippingAddress

``` swift
public struct ShippingAddress: Codable {

	/// City/District/Suburb/Town/Village
	public var city: String?

	/// 2-letter country code
	public var country: String?

	/// Address line 1 (Street address/PO Box/Company name).
	public var line1: String?

	/// Address line 2 (Apartment/Suite/Unit/Building).
	public var line2: String?

	/// Zip/Postal Code.
	public var postal_code: String?

	/// State/County/Province/Region.
	public var state: String?
}

```

