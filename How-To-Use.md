# Data Models

## Mobilitybox

The first step is to call the `setup` method from the `Mobilitybox` class. This initializes some features used internally by the sdk. 
You have to pass a `SharedPreferences` object and you can also pass a `MobilityboxAPI.Config` to define which Mobilitybox API Backend Environment is used (f.e. production, integration, alpha etc. )

<br>

```kotlin
import com.vesputi.mobilitybox_ticketing_android.models.*

Mobilitybox.setup(getSharedPreferences("MobilityboxStore", Context.MODE_PRIVATE))
// or: 
Mobilitybox.setup(getSharedPreferences("MobilityboxStore", Context.MODE_PRIVATE), MobilityboxApi.MobilityboxApiConfig("https://api.themobilitybox.com/v2"))

```

<br>

## Mobilitybox Coupon

The `MobilityboxCoupon` Class contains a `MobilityboxProduct` and the information if the coupon was activated. The basic concept of creating a `MobilityboxCoupon` is to initialize `MobilityboxCouponCode` with your received `couponId` from the booking process and fetch it with: 

`MobilityboxCouponCode.fetchCoupon(completion: (coupon: MobilityboxCoupon) -> (Unit))`

Or optional with a failure callback:

`MobilityboxCouponCode.fetchCoupon(completion: (coupon: MobilityboxCoupon) -> (Unit), failure: ((error: MobilityboxError) -> Unit)? = null)`

<br>

```kotlin
import com.vesputi.mobilitybox_ticketing_android.models.*

var coupon: MobilityboxCoupon

// only success callback:
MobilityboxCouponCode("mobilitybox-coupon-abcdef").fetchCoupon({ fetchedCoupon ->
    coupon = fetchedCoupon
})

// success and failure callback:
MobilityboxCouponCode("mobilitybox-coupon-abcdef").fetchCoupon({ fetchedCoupon ->
    coupon = fetchedCoupon
}) { mobilityboxError ->
    Log.e("FETCH_COUPON", "Error fetching Coupon: ${mobilityboxError.toString()})
}

```

<br>

### Coupon Activation

You can activate a Coupon by calling the activate function. 

>**Attention:** the `MobilityboxIdentificationMedium.identificationMediumJson` has to contain user data conforming the identification medium schema of the booked product of the Coupon.

`MobilityboxCoupon.activate(identificationMedium: MobilityboxIdentificationMedium, completion: (MobilityboxTicketCode) -> (Unit))`

<br>

## Mobilitybox Ticket

A `MobilityboxTicket` contains all relevant information to show a Ticket to the control personal in public transport. The `MobilityboxTicket` is received similar to the Coupon. To create it, you have to call:
 
`MobilityboxTicketCode.fetchTicket(completion: (coupon: MobilityboxTicket) -> (Unit))`

Or optional with a failure callback:

`MobilityboxTicketCode.fetchTicket(completion: (coupon: MobilityboxTicket) -> (Unit), failure: ((error: MobilityboxError) -> (Unit))? = null)`

A `MobilityboxTicketCode` is received in the completion callback after activating a Coupon.

> **Attention:** The ticket activation and generation is an async process. You will receive directly a `ticketId` but it could take some seconds until the ticket is available to fetch in the backend. Use the failure callback of the `fetchTicket` method to check if it is a `MobilityboxError.RETRY_LATER` error. That means the ticket is not ready yet and you have to try it later. We suggest a retry interval of 2 seconds in order to avoid unnecessary network requests.

<br> 

> **Attention:** The Mobilitybox API is build in a way that a ticket can only be fetched once. So make sure to save ticket when receiving it.

<br>

```kotlin
import com.vesputi.mobilitybox_ticketing_android.models.*

var ticket: MobilityboxTicket

// only success callback: 
MobilityboxTicketCode("mobilitybox-ticket-abcdef").fetchTicket({ fetchedTicket ->
    ticket = fetchedTicket
})

// or optional with a failure callback 
MobilityboxTicketCode("mobilitybox-ticket-abcdef").fetchTicket({ fetchedTicket ->
    ticket = fetchedTicket
}) { mobilityboxError ->
    Log.e("FETCH_TICKET", "Error fetching Ticket: ${mobilityboxError.toString()})
    // if (mobilityboxError == MobilityboxError.RETRY_LATER) then retry fetch after a few seconds
}
```

<br>

## Mobilitybox Identification Medium

The `MobilityboxIdentificationMedium` class contains a json string containing a identification medium based on the identification medium schemas provided by products. (JSON Schema describing which user data is needed to activate a Coupon)

Example: `"{\"identification_medium\":{\"photo_id\":{ ... }}}"`

<br>

## Identification View and Mobilitybox Ticket Rendering Engine

The `MobilityboxIdentificationViewEngine` and `MobilityboxTicketRenderingEngine` are used to tell the `MobilityboxIdentificationFragment` and `MobilityboxTicketInspectionFragment` how to display their content. To prevent the views from initializing an engine every time they are used, they are getting initialized when you call `Mobilitybox.setup`

<br>


