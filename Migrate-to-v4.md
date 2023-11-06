The Mobilitybox Ticketing Library for Android v4 introduces tariff settings and tariff settings schema and implements the changes to attributes by the Mobilitybox API v4. This document summarizes the most important changes and walks you through how to upgrade an application using v3 of the Mobilitybox Ticketing Library for Android to v4.

## Setup Mobilitybox

If you setup the `Mobilitybox` with a custom URL, make sure that you use from now on the Mobilitybox API v4:

```kotlin
Mobilitybox.setup(getSharedPreferences("MobilityboxStore", Context.MODE_PRIVATE), MobilityboxApi.MobilityboxApiConfig("https://api.themobilitybox.com/v4"))
```

## Attribute changes and additions

```kotlin
MobilityboxCoupon.tariff_settings: JsonElement? // saved tariff settings for coupon
MobilityboxCoupon.tariff_settings_valid: Boolean? // indicates if saved tariff settings are valid and coupon can be activated
MobilityboxProduct.tariff_settings_schema: JsonElement // JSON-Schema of the tariff settings
MobilityboxSubscription.original_subscription_id: String? = "mobilitybox-subscription-uuid"
MobilityboxSubscription.restored_subscription_id: String? = "mobilitybox-subscription-uuid"
MobilityboxSubscription.subscription_reorderable: Boolean? // indicates if subscription can be reordered
MobilityboxSubscription.subscription_cycles: ArrayList<MobilityboxSubscriptionCycle> // complete list of subscription cycles
```

## MobilityboxIdentificationFragment changes

The view also renders tariff settings forms if product requires it (MobilityboxProduct.tariff_settings_schema is not null).
By default the MobilityboxIdentificationFragment automatically send the MobilityboxTariffSettings to the coupon activate function, when the users clicks the activate button (if the MobilityboxProduct.tariff_settings_schema is present).

## MobilityboxCoupon.activate changes

The v4 adds optional parameter MobilityboxTariffSettings to the activate function. When the product doesn't need tariff settings there is no change needed.

```kotlin
fun activate(identificationMedium: MobilityboxIdentificationMedium, tariffSettings: MobilityboxTariffSettings, completion: (MobilityboxTicketCode) -> (Unit), activationStartDateTime: Date? = null, failure: ((error: MobilityboxError) -> Unit)? = null)
```