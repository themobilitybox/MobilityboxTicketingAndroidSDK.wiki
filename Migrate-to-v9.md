# Overview

The Mobilitybox Ticketing Library for Android v9 supports the functionality of reactivate Coupons multiple times.


# Setup Mobilitybox

If you setup the `Mobilitybox` with a custom URL, make sure that you use from now on the Mobilitybox API v9:

```kotlin
Mobilitybox.setup(
    getSharedPreferences("MobilityboxStore", Context.MODE_PRIVATE),
    MobilityboxApi.MobilityboxApiConfig("https://api.themobilitybox.com/v9")
)
```

--- 

# Multiple Coupon Reactivation


Starting with version 9 of the Mobilitybox Ticketing Library for Android, coupons can now be reactivated multiple times using the same reactivation_key. Each reactivation returns the same ticket_id, enabling seamless multi-app support without the need for state restoration or monthly sharing.

## ! Important Notes on Reactivation before Migration

Before migrating to version 9 of the Mobilitybox Ticketing Library for Android, please review the following important behavior changes related to ticket reactivation. These changes may impact how tickets are stored and managed in your app.

When a `MobilityboxTicket` is successfully reactivated, its `wasReactivated: Boolean?` property will be set to true. It is important to persist this updated state after receiving the completion callback to avoid triggering additional reactivations or re-adding the same ticket to the app.

In addition, it is strongly recommended to compare the ticket_id of the returned `MobilityboxTicketCode` with the IDs of any existing tickets. This ensures that duplicate entries are not inadvertently added to the app.


## Updated reactivate Function

A new optional parameter `checkIfCouponIsReactivatable: Boolean` has been added to the `MobilityboxTicket.reactivate()` function:

```kotlin
fun reactivate(
    completion: (ticketCode: MobilityboxTicketCode) -> Unit,
    failure: ((error: MobilityboxError) -> Unit)? = null
)

fun reactivate(
    checkIfCouponIsReactivatable: Boolean,
    completion: (ticketCode: MobilityboxTicketCode) -> Unit,
    failure: ((error: MobilityboxError) -> Unit)? = null
)
```

## Behavior in SDK Versions Prior to v9

In versions prior to v9, the SDK automatically sets `checkIfCouponIsReactivatable` to true. This causes the SDK to validate that the subscription’s `coupon_reactivatable` attribute is true before initiating the reactivation request.

## Skipping the Reactivation Check

If you want to skip this validation in v9 or later, explicitly set `checkIfCouponIsReactivatable` to false when calling `reactivate()`. This allows the coupon to be reactivated regardless of the subscription’s `coupon_reactivatable` flag.

--- 


# Changes to the Mobilitybox Ticket Card Layout

Starting with SDK version 9, the Mobilitybox Ticket Card layout includes a new Details TextView, located directly below the title TextView.

By default, this TextView is hidden. However, it can be used to display additional ticket information—such as the passenger name—if needed.

## Example: Displaying the Passenger Name in the Details View

You can populate the Details TextView with custom content like this:

```kotlin

import com.vesputi.mobilitybox_ticketing_android.R as MobilityboxR

val detailsTextView = cardView.findViewById<TextView>(MobilityboxR.id.detailsTextView)
detailsTextView.visibility = View.VISIBLE

val passengerName = ticket.getPassengerName()
if (passengerName != null) {
    holder.detailsTextView.text = "${passengerName}"
}
```