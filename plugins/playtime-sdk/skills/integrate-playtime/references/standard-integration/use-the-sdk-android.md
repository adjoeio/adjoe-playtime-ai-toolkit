# Use the SDK

This guide covers the complete Catalog integration flow for displaying the Playtime catalog in your app.

> **Tip**
>
> Using an AI coding agent?
>
> Agent Skills for new integrations are available in the
> [adjoe Playtime AI Toolkit](https://github.com/adjoeio/adjoe-playtime-ai-toolkit).

## Initialize the SDK

Verify the SDK is installed correctly:

```kotlin
import io.adjoe.sdk.Playtime
```

If the import resolves without errors, proceed with initialization.

> **Info**
>
> Initialization behavior
>
> Initialize Playtime as early as possible in the app lifecycle: preferably from
> `Application.onCreate` on Android, during app launch on iOS, or during React Native app startup.
> If the user identity is not available then, initialize again as soon as it is available.
>
> The SDK does not initialize implicitly. Wait for `initPlaytime` to complete successfully before
> calling any other SDK method.

To change a mutable, non-UA initialization value, call `initPlaytime` again and wait for it to
complete.

The backend records `uaNetwork`, `uaChannel`, and `uaCampaignName` independently. Each field can
change from `null` to its first non-null value, but that recorded value cannot be cleared or
replaced. Re-initialization does not reset it.

```kotlin
import io.adjoe.sdk.Playtime
import io.adjoe.sdk.InitOptions
import io.adjoe.sdk.PlaytimeInitListener
import io.adjoe.sdk.PlaytimeException

val options = InitOptions(
    sdkHash = "YOUR_SDK_HASH",
    userId = "user_123"
)

Playtime.initPlaytime(applicationContext, options, object : PlaytimeInitListener {
    override fun onSuccess() {
        // SDK is ready
    }
    override fun onError(exception: PlaytimeException) {
        // Handle error
    }
})
```

> **Note**
>
> Which initialization method to use
>
> Use `Playtime.initPlaytime(context, options, listener)`, available starting with version 5.1.6. It
> works whether or not `PlaytimeInitProvider` is enabled. You can pass any context, such as your
> `Application` or an `Activity`. The SDK keeps only the application context.
>
> `Playtime.initPlaytime(options, listener)` is still supported, but it works only while
> `PlaytimeInitProvider` is enabled, which is the default. If you
> [disable the provider](https://test-docs.adjoe.zone/rewarded-solutions/sdks/standard-integration/use-the-sdk-android/#disable-playtimeinitprovider),
> it fails with `PlaytimeException.MISSING_APPLICATION_CONTEXT`.

### InitOptions Parameters

| Parameter        | Type                  | Required | Default       | Description                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ---------------- | --------------------- | -------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sdkHash`        | `String`              | Yes      | —             | SDK hash from the adjoe dashboard. It must match this app's package name or bundle ID.                                                                                                                                                                                                                                                                                                                                                        |
| `userId`         | `String`              | No       | `null`/`nil`  | Stable, persistent, non-PII identifier used for reward attribution. It is not required for the first initialization, but initialize again with it before TOS consent or requesting campaigns. It is also required before displaying the Catalog. Generate and persist an ID for anonymous users. Must be a valid UTF-8 string. IDs in other encodings (for example Latin-1) or with invalid characters can cause issues with rewarding users. |
| `userProfile`    | `PlaytimeUserProfile` | No       | `null`/`nil`  | Optional targeting information. See the nested fields below.                                                                                                                                                                                                                                                                                                                                                                                  |
| `extensions`     | `PlaytimeExtensions`  | No       | `null`/`nil`  | Publisher sub-IDs returned in S2S payout callbacks. See the nested fields below.                                                                                                                                                                                                                                                                                                                                                              |
| `language`       | `String`              | No       | Device locale | ISO 639-1 language code that overrides the device language for SDK content.                                                                                                                                                                                                                                                                                                                                                                   |
| `uaNetwork`      | `String`              | No       | `null`/`nil`  | User-acquisition network. The backend accepts the first non-null value for this user and does not allow it to be cleared or replaced.                                                                                                                                                                                                                                                                                                         |
| `uaChannel`      | `String`              | No       | `null`/`nil`  | User-acquisition channel, such as `video` or `offerwall`. It has the same first-non-null persistence rule.                                                                                                                                                                                                                                                                                                                                    |
| `uaCampaignName` | `String`              | No       | `null`/`nil`  | User-acquisition campaign name. This replaces v4 `uaSubPublisherEncrypted`; it is sent using that backend field and has the same first-non-null persistence rule. v4 `uaSubPublisherCleartext` has no v5 replacement.                                                                                                                                                                                                                         |
| `country`        | `String`              | No       | `null`/`nil`  | ISO 3166-1 alpha-2 code used to map a user to a reward currency. Use only for multiple cash currencies. The SDK trims and uppercases it. It can be set only once per user and does not override device location.                                                                                                                                                                                                                              |

### PlaytimeUserProfile fields

| Parameter  | Type                              | Required | Description                                                                                  |
| ---------- | --------------------------------- | -------- | -------------------------------------------------------------------------------------------- |
| `gender`   | `PlaytimeGender`                  | No       | Male, female, or unknown, using the platform's corresponding enum value.                     |
| `birthday` | Platform date / ISO 8601 `String` | No       | Birthday used for targeting. React Native accepts an ISO 8601 string; native SDKs use dates. |

### PlaytimeExtensions fields

| Parameter                 | Type     | Required | Description                                                 |
| ------------------------- | -------- | -------- | ----------------------------------------------------------- |
| `subId1` through `subId5` | `String` | No       | Optional publisher values returned in S2S payout callbacks. |

Keep string values URL-safe and do not put PII in user IDs, UA fields, or sub-IDs.

## Check SDK Status

Before showing the catalog, check `getStatus()` to verify campaign availability.

```kotlin
val status = Playtime.getStatus()

if (status.isInitialized && status.details.campaignsAvailable) {
    // Safe to show catalog
}
```

Check `campaignsAvailable` before showing the catalog. If campaigns are unavailable, use `campaignsState` to understand why and adapt your UI.

**Campaign States:**

| State             | Description                                           |
| ----------------- | ----------------------------------------------------- |
| `READY`           | Campaigns are available and can be shown              |
| `BLOCKED`         | User is blocked from seeing campaigns                 |
| `VPN_DETECTED`    | A VPN was detected; campaigns are unavailable         |
| `GEO_MISMATCH`    | User's location doesn't match the app's target region |
| `NOT_INITIALIZED` | The SDK has not completed initialization              |

> **Note**
>
> Test users
>
> Test users can still get campaigns from `getCampaigns()` while `campaignsAvailable` is `false`, for example in a blocked or mismatched country. This happens only for test users. For real users, `campaignsAvailable` is reliable.

> **Warning**
>
> The `isFraud` flag is purely informational. Do not hide campaigns based on fraud status — the SDK already manages the experience for flagged users.

## Record the Placement Impression

Call `executeImpressionEvent` every time the button or placement that opens the catalog becomes visible, for example in `onResume` of the screen that shows it. Analytics delivery is fire-and-forget, so this does not add network delay.

This required step records how many users see the catalog entry point so you can measure conversion from placement views to catalog opens. Pass the predefined `CatalogPlacement` that describes the entry point, or use `CatalogPlacement.Custom("value")` when none applies.

```kotlin
override fun onResume() {
    super.onResume()
    // The catalog entry point is now visible.
    Playtime.executeImpressionEvent(
        placement = CatalogPlacement.Navbar,
        listener = object : PlaytimeImpressionEventListener {
            override fun onSuccess() {
                // The impression is recorded locally.
            }

            override fun onError(exception: PlaytimeException) {
                // Handle or log the error.
            }
        }
    )
}
```

> **Warning**
>
> Record the impression when the entry point is shown, not when it is tapped
>
> Call `executeImpressionEvent` when the button, banner or tab that opens the catalog appears on
> screen. Do not call it in the tap handler right before `showCatalog`. Impressions count how many
> users see the entry point. Recording them on tap makes your placement views equal your catalog
> opens and hides the real conversion rate.

You do not need to wait for the impression to finish before the user can tap the entry point. If
the impression has not been recorded yet when you call `showCatalog`, the catalog opens with a
loading screen and shows its content once the impression is recorded.

Each impression stays valid for 30 minutes. Call `executeImpressionEvent` again every time the
entry point is shown, for example when the user returns to the screen. If no impression was
recorded in the last 30 minutes and none arrives, `showCatalog` fails.

`onSuccess` confirms that the impression was recorded locally; it does not wait for analytics delivery. The placement passed here and the placement in `CatalogOptions` are independent and do not need to match.

## Show the Catalog

`showCatalog` displays the adjoe offerwall UI. Call it when the user taps the catalog entry point. It accepts optional `CatalogOptions` for placement and category filtering.

> **Info**
>
> userId Required
>
> `userId` must be set in `InitOptions` before calling `showCatalog`. If you initialize at app start without a userId (e.g., before login), you must call `initPlaytime` again with the userId once it's available.

```kotlin
import io.adjoe.sdk.CatalogOptions
import io.adjoe.sdk.CatalogPlacement
import io.adjoe.sdk.PlaytimeCatalogLaunchListener

val catalogOptions = CatalogOptions(
    placement = CatalogPlacement.Navbar
)

catalogButton.setOnClickListener {
    Playtime.showCatalog(activity, catalogOptions, object : PlaytimeCatalogLaunchListener {
        override fun onCatalogLaunched() {
            // Catalog activity was launched
        }
        override fun onError(exception: PlaytimeException) {
            // Handle error
        }
    })
}
```

### CatalogOptions Parameters

| Parameter      | Type               | Required | Default              | Description                                                                                                                                                          |
| -------------- | ------------------ | -------- | -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `placement`    | `CatalogPlacement` | No       | `null`               | Where the catalog is triggered from. See [API Reference](https://test-docs.adjoe.zone/rewarded-solutions/sdks/api-reference/#catalogplacement) for predefined values, or use `.Custom("value")`. |
| `category`     | `AppCategory`      | No       | `AppCategory.GAMING` | If omitted, the SDK uses the gaming category. Specify `NON_GAMING` or `BOTH` to request another category selection.                                                  |
| `promotionTag` | `String`           | No       | `null`               | Tag for user-level promotions. See [User Level Promos](https://test-docs.adjoe.zone/rewarded-solutions/sdks/resources/user-level-promos/).                                                       |
| `metadata`     | `PlaytimeMetadata` | No       | `null`               | Request metadata returned in S2S payouts. Contains optional `metadata1` and `metadata2` strings.                                                                     |

See [CatalogPlacement and AppCategory](https://test-docs.adjoe.zone/rewarded-solutions/sdks/api-reference/#option-values) for every predefined value and custom-value syntax.

## Handle Errors

All SDK methods can produce a `PlaytimeException`. Use `isRetryable` to decide whether to retry.

```kotlin
override fun onError(exception: PlaytimeException) {
    val code = exception.code           // e.g., "PlaytimeServerException.FORBIDDEN"
    val type = exception.errorType      // e.g., PlaytimeErrorType.NETWORK
    val retryable = exception.isRetryable
    val message = exception.message

    when (exception.errorType) {
        PlaytimeErrorType.NETWORK -> {} // Retry after delay
        PlaytimeErrorType.NETWORK_VPN -> {} // Ask user to disable VPN
        PlaytimeErrorType.API -> {} // Server error, retry later
        PlaytimeErrorType.SDK_CONFIG -> {} // Check your InitOptions
        PlaytimeErrorType.RESPONSE_FORMAT -> {} // Report to adjoe
        PlaytimeErrorType.UNKNOWN -> {} // Unexpected error
    }
}
```

All SDK methods can produce a `PlaytimeException` with these structured fields:

| Field         | Type              | Description                                                                                                                                               |
| ------------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `code`        | String            | Machine-readable error identifier. The format differs per platform, e.g. `"PlaytimeServerException.FORBIDDEN"` (Android) or `"NetworkError.failed"` (iOS) |
| `errorType`   | PlaytimeErrorType | Categorized error type (see below)                                                                                                                        |
| `isRetryable` | Boolean           | Whether the operation can be safely retried                                                                                                               |
| `message`     | String            | Human-readable error description                                                                                                                          |

**Error Types:**

| Error Type                            | Description                                       | Retryable |
| ------------------------------------- | ------------------------------------------------- | --------- |
| `NETWORK` / `.network`                | Network connectivity issue                        | Yes       |
| `NETWORK_VPN` / `.networkVPN`         | VPN detected, blocking requests                   | No        |
| `API` / `.api`                        | Server returned an error                          | Sometimes |
| `RESPONSE_FORMAT` / `.responseFormat` | Unexpected response format                        | No        |
| `SDK_CONFIG` / `.sdkConfig`           | Invalid SDK configuration (e.g., missing sdkHash) | No        |
| `UNKNOWN` / `.unknown`                | Unexpected error                                  | No        |

> **Note**
>
> Wrong or unknown SDK hash
>
> A wrong SDK hash is reported as `API`, not `SDK_CONFIG`, whenever it reaches the server:
>
> *
>
>   **Android** sends any hash to the server. An unknown hash fails with code `PlaytimeServerException.FORBIDDEN` (HTTP 403).
> *
>
>   **iOS** first checks that the hash is a valid MD5 hash. If it is not, `initPlaytime` fails right away with `.sdkConfig` and code `InitializationRequestError.invalidSDKHash`, without a network request. A well-formed but unknown hash fails with `.api` and code `NetworkError.failed` (HTTP 403).
>
>

If you [disable `PlaytimeInitProvider`](#disable-playtimeinitprovider) and call `initPlaytime(options, listener)` without a context, initialization fails with `PlaytimeException.MISSING_APPLICATION_CONTEXT`. Use `initPlaytime(context, options, listener)` instead.

## Set Up Server-to-Server Payouts

Finally, set up [Server-to-Server (S2S) payouts](https://test-docs.adjoe.zone/rewarded-solutions/setting-up-rewarding/server-to-server-payouts/) so your backend can receive payout callbacks and distribute rewards to users.

## Complete Example

```kotlin
import android.os.Bundle
import android.widget.Button
import androidx.appcompat.app.AppCompatActivity
import io.adjoe.sdk.Playtime
import io.adjoe.sdk.InitOptions
import io.adjoe.sdk.CatalogOptions
import io.adjoe.sdk.CatalogPlacement
import io.adjoe.sdk.PlaytimeInitListener
import io.adjoe.sdk.PlaytimeCatalogLaunchListener
import io.adjoe.sdk.PlaytimeImpressionEventListener
import io.adjoe.sdk.PlaytimeException

class RewardsActivity : AppCompatActivity() {

    private lateinit var catalogButton: Button

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_rewards)
        catalogButton = findViewById(R.id.catalog_button)
        catalogButton.isEnabled = false

        // 1. Initialize (ideally from Application.onCreate)
        val options = InitOptions(
            sdkHash = "YOUR_SDK_HASH",
            userId = "user_123"
        )

        Playtime.initPlaytime(applicationContext, options, object : PlaytimeInitListener {
            override fun onSuccess() {
                // 2. Check status
                val status = Playtime.getStatus()
                if (status.details.campaignsAvailable) {
                    catalogButton.isEnabled = true
                    recordImpression()
                }
            }

            override fun onError(exception: PlaytimeException) {
                // Handle initialization error
            }
        })

        // 4. Open the catalog when the user taps the entry point
        catalogButton.setOnClickListener {
            Playtime.showCatalog(
                this,
                CatalogOptions(placement = CatalogPlacement.Navbar),
                object : PlaytimeCatalogLaunchListener {
                    override fun onCatalogLaunched() { }
                    override fun onError(exception: PlaytimeException) { }
                }
            )
        }
    }

    override fun onResume() {
        super.onResume()
        // 3. Record the impression every time the entry point is shown again
        if (Playtime.getStatus().isInitialized && catalogButton.isEnabled) {
            recordImpression()
        }
    }

    private fun recordImpression() {
        Playtime.executeImpressionEvent(
            placement = CatalogPlacement.Navbar,
            listener = object : PlaytimeImpressionEventListener {
                override fun onSuccess() { }
                override fun onError(exception: PlaytimeException) { }
            }
        )
    }
}
```

## API Reference

Full method signatures and type documentation:

*

  [Android SDK Reference](https://playtime-api-reference.adjoe.io/monetize/android/5.1.6/basic/index.html)

## Verification Checklist

1.

   Wait for initialization before calling another SDK method.
2.

   Confirm status reports that campaigns are available.
3.

   Record the placement impression whenever the entry point becomes visible, not when it is tapped.
4.

   Open the catalog from the tap handler of the entry point.
5.

   Handle structured errors and retry only retryable failures.
6.

   Test initialization, status, impression recording, and catalog presentation on a physical device.

## Health-check event at app start (Optional)

At app start, the Playtime SDK sends a lightweight health-check event to adjoe's servers, even if you have not initialized it yet. If you [disable `PlaytimeInitProvider`](#disable-playtimeinitprovider), the event is sent only when you initialize the SDK. It is used to monitor the technical performance of the SDK. It is sent at most once per device per day. It contains no personal data from the device and does not create a Playtime user entity on the backend. **If you do not want this event to be sent**, add the following inside `<application>` in your `AndroidManifest.xml`:

AndroidManifest.xml

```xml
<meta-data
    android:name="io.adjoe.Playtime.DISABLE_SESSION_START"
    android:value="true" />
```

## Disable `PlaytimeInitProvider` (Optional)

By default, the Playtime SDK registers a `PlaytimeInitProvider` in your app's manifest. Android
starts it when your app launches, before `Application.onCreate`. It gives the SDK your application
context and sends the [health-check event](#health-check-event).

If you do not want any Playtime SDK code to run before your app calls the SDK, disable the
provider. Add the following inside `<application>` in your `AndroidManifest.xml`:

AndroidManifest.xml

```xml
<provider
    android:name="io.adjoe.sdk.internal.PlaytimeInitProvider"
    android:authorities="${applicationId}.io.adjoe.sdk.playtime.container"
    tools:node="remove" />
```

Declare `xmlns:tools="http://schemas.android.com/tools"` on the `<manifest>` element if it is not
there yet. Instead of `tools:node="remove"`, you can also keep the entry and set
`android:enabled="false"` and `android:exported="false"` on it.

When the provider is disabled:

*

  Initialize the SDK with `Playtime.initPlaytime(context, options, listener)`.
  `Playtime.initPlaytime(options, listener)` fails with
  `PlaytimeException.MISSING_APPLICATION_CONTEXT`.
*

  The health-check event is sent when you initialize the SDK, not at app start.

> **Warning**
>
> Initialize before you call other SDK methods
>
> Until you call `Playtime.initPlaytime(context, options, listener)`, the SDK has no context. Calls
> to `PlaytimeStudio` methods, the Drop-In Shelf, `teardown()` and `executeImpressionEvent()` report
> `PlaytimeNotInitializedException.SDK_NOT_INITIALIZED`, and `getStatus()` returns a status with
> `isInitialized = false`.

This option requires Playtime SDK 5.1.6 or later and applies to native Android integrations.
