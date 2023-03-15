# Data Models

## Mobilitybox

The first step is to call the `setup` method from the `Mobilitybox` class. This initializes some features used internally by the sdk. 
You have to pass a `SharedPreferences` object and you can also pass a `MobilityboxAPI.Config` to define which Mobilitybox API Backend Environment is used (f.e. production, integration, alpha etc. )

<br>

```kotlin
import com.vesputi.mobilitybox_ticketing_android.models.*

Mobilitybox.setup(getSharedPreferences("MobilityboxStore", Context.MODE_PRIVATE))
// or: 
Mobilitybox.setup(getSharedPreferences("MobilityboxStore", Context.MODE_PRIVATE), MobilityboxApi.MobilityboxApiConfig("https://api.themobilitybox.com/v3"))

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

Optionally you can also pass the `activationStartDateTime: Date` to specify the time when the ticket should be valid from.

And optionally with a failure callback

`MobilityboxCoupon.activate(identificationMedium: MobilityboxIdentificationMedium, completion: (MobilityboxTicketCode) -> (Unit), activationStartDateTime: Date? = null, failure: ((error: MobilityboxError) -> Unit)? = null)`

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

#### Ticket Validity

With MobilityboxTicket.validity() -> MobilityboxTicketValidity you can check which status the ticket has. There are 3 states:

* `MobilityboxTicketValidity.FUTURE`: when the ticket is validity starts in the future
* `MobilityboxTicketValidity.VALID`: when the ticket is currently valid
* `MobilityboxTicketValidity.EXPIRED`: when the ticket is expired and not valid anymore

<br>

## Mobilitybox Identification Medium

The `MobilityboxIdentificationMedium` class contains a json string containing a identification medium based on the identification medium schemas provided by products. (JSON Schema describing which user data is needed to activate a Coupon)

Example: `"{\"identification_medium\":{\"photo_id\":{ ... }}}"`

<br>

## Identification View and Mobilitybox Ticket Rendering Engine

The `MobilityboxIdentificationViewEngine` and `MobilityboxTicketRenderingEngine` are used to tell the `MobilityboxIdentificationFragment` and `MobilityboxTicketInspectionFragment` how to display their content. To prevent the views from initializing an engine every time they are used, they are getting initialized when you call `Mobilitybox.setup`

<br>

## Subscriptions

When the `MobilityboxCoupon` belongs to a subscribable product, the Coupon contains a `subscription: MobilityboxSubscription` attribute. The activated Ticket can then be reactivated if the subscription was reordered with the Mobilitybox API. When the reactivation is successful it will return a MobilityboxTicketCode, similar to the coupon activate function.

`MobilityboxTicket.reactivate(completion: (ticketCode: MobilityboxTicketCode) -> (Unit), failure: ((error: MobilityboxError?) -> (Unit))? = null)`

<br>

# Views 

There are prebuild Fragments and Layouts to integrate a full interaction flow from displaying a Coupon, to activating it with the identification form up to displaying a ticket and inspect it.

<br>

## Mobilitybox Card Layout

To show a coupon or ticket in your app, for example in a RecyclerView, you can use the `mobilitybox_ticket_card` layout and change the attributes how you like it. 
Following options you can change:

```kotlin
findViewById<TextView>(R.id.titleTextView) // title of ticket, coupon (.text, .setTextColor())
findViewById<TextView>(R.id.descriptionTextView) // description of ticket, coupon (.text, .setTextColor())
findViewById<TextView>(R.id.imageButtonTextView) // action button of ticket, coupon (.text, .setTextColor(), .backgroundTintList)
findViewById<TextView>(R.id.addedAtText) // text for when card was added (.text, .setTextColor())
```

<br>

## Mobilitybox Bottom Sheet Fragment

The `MobilityboxBottomSheetFragment` is a wrapper around the `MobilityboxIdentificationFragment` and `MobilityboxTicketInspectionFragment`. It shows a Bottom sheet when opened. It gets initialized with a `MobilityboxCoupon` or a `MobilityboxTicket` and optional `ticketElementId` referencing the passed object.



```kotlin
import com.vesputi.mobilitybox_ticketing_android.models.*
import com.vesputi.mobilitybox_ticketing_android.views.MobilityboxBottomSheetFragment

var coupon: MobilityboxCoupon
var ticket: MobilityboxTicket

// ...

var couponBottomSheet = MobilityboxBottomSheetFragment.newInstance(coupon, coupon.id)
couponBottomSheet(supportFragmentManager, "Identification View")
supportFragmentManager
    .setFragmentResultListener("activateCoupon", this) { requestKey, bundle ->
        val ticketCode = bundle.getParcelable("ticketCode") as MobilityboxTicketCode?
        val oldTicketElementId = bundle.getString("ticketElementId") // passed coupon id
        if (ticketCode != null) {
            // do things with ticketCode, f.e. fetch ticket
        }
    }
supportFragmentManager
    .setFragmentResultListener("activateCouponFailure", this) { requestKey, bundle ->
        // handle error while activating coupon
    }
// ...

var ticketBottomSheet = MobilityboxBottomSheetFragment.newInstance(ticket, ticket.id)
ticketBottomSheet(supportFragmentManager, "Ticket Inspection View")

```

<br>

## Mobilitybox Identification Fragment

The `MobilityboxIdentificationFragment` shows a form where it asks for the minimal amount of user personal information needed in that region to get the ticket. Often there is a selection of multiple options. 

You have to pass a `MobilityboxCoupon` and configure a callback function, which is called when the activate button is pressed. Optionally you can pass the activationStartDateTime which specify when the ticket should be valid from. After this action the coupon will be activated in the background and a `MobilityboxTicketCode` is received.

This Fragment is mainly used by the `MobilityboxBottomSheetFragment`
<br>

## Mobilitybox Ticket Inspection Fragment

With the `MobilityboxTicketInspectionFragment` you can inspect a Ticket and display all information needed to show in front of ticket inspector. You need to pass a MobilityboxTicket.

<br>
