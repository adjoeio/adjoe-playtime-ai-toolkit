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

```swift
import PlaytimeSDK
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

```swift
import PlaytimeSDK

let options = InitOptions(
    sdkHash: "YOUR_SDK_HASH",
    userId: "user_123"
)

do {
    try await Playtime.initPlaytime(options: options)
    // SDK is ready
} catch let error as PlaytimeException {
    // Handle error
} catch {
    // Any other error
}
```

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

```swift
do {
    let status = try await Playtime.getStatus()

    if status.isInitialized && status.details.campaignsAvailable {
        // Safe to show catalog
    }
} catch let error as PlaytimeException {
    // Handle error
} catch {
    // Any other error
}
```

Check `campaignsAvailable` before showing the catalog. If campaigns are unavailable, use `campaignsState` to understand why and adapt your UI.

**Campaign States:**

| State             | Description                                           |
| ----------------- | ----------------------------------------------------- |
| `.ready`          | Campaigns are available and can be shown              |
| `.blocked`        | User is blocked from seeing campaigns                 |
| `.vpnDetected`    | A VPN was detected; campaigns are unavailable         |
| `.geoMismatch`    | User's location doesn't match the app's target region |
| `.notInitialized` | The SDK has not completed initialization              |

> **Note**
>
> Test users
>
> Test users can still get campaigns from `getCampaigns()` while `campaignsAvailable` is `false`, for example in a blocked or mismatched country. This happens only for test users. For real users, `campaignsAvailable` is reliable.

> **Warning**
>
> The `isFraud` flag is purely informational. Do not hide campaigns based on fraud status — the SDK already manages the experience for flagged users.

## Record the Placement Impression

Call `executeImpressionEvent` every time the button or placement that opens the catalog becomes visible, for example in `viewDidAppear` or SwiftUI `.onAppear`. Analytics delivery is fire-and-forget, so this does not add network delay.

This required step records how many users see the catalog entry point so you can measure conversion from placement views to catalog opens. Pass the predefined `CatalogPlacement` that describes the entry point, or use `.custom("value")` when none applies.

```swift
override func viewDidAppear(_ animated: Bool) {
    super.viewDidAppear(animated)
    // The catalog entry point is now visible.
    Task {
        try? await Playtime.executeImpressionEvent(catalogPlacement: .navbar)
    }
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

The method returns after recording the impression locally and does not wait for analytics delivery. The placement passed here and the placement in `CatalogOptions` are independent and do not need to match.

## Show the Catalog

`showCatalog` displays the adjoe offerwall UI. Call it when the user taps the catalog entry point. It accepts optional `CatalogOptions` for placement and category filtering.

> **Info**
>
> userId Required
>
> `userId` must be set in `InitOptions` before calling `showCatalog`. If you initialize at app start without a userId (e.g., before login), you must call `initPlaytime` again with the userId once it's available.

```swift
@IBAction func catalogButtonTapped(_ sender: UIButton) {
    let catalogOptions = CatalogOptions(
        placement: .navbar
    )

    Task {
        do {
            try await Playtime.showCatalog(catalogOptions: catalogOptions)
        } catch let error as PlaytimeException {
            // Handle error
        } catch {
            // Any other error
        }
    }
}
```

### CatalogOptions Parameters

| Parameter      | Type               | Required | Default   | Description                                                                                                                                                          |
| -------------- | ------------------ | -------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `placement`    | `CatalogPlacement` | No       | `nil`     | Where the catalog is triggered from. See [API Reference](https://test-docs.adjoe.zone/rewarded-solutions/sdks/api-reference/#catalogplacement) for predefined values, or use `.custom("value")`. |
| `category`     | `AppCategory`      | No       | `.gaming` | If omitted, the SDK uses the gaming category. Specify `.nonGaming` or `.both` to request another category selection.                                                 |
| `promotionTag` | `String`           | No       | `nil`     | Tag for user-level promotions. See [User Level Promos](https://test-docs.adjoe.zone/rewarded-solutions/sdks/resources/user-level-promos/).                                                       |
| `metadata`     | `PlaytimeMetadata` | No       | `nil`     | Request metadata returned in S2S payouts. Contains optional `metadata1` and `metadata2` strings.                                                                     |

See [CatalogPlacement and AppCategory](https://test-docs.adjoe.zone/rewarded-solutions/sdks/api-reference/#option-values) for every predefined value and custom-value syntax.

## Handle Errors

All SDK methods throw `PlaytimeException`. Use `isRetryable` to decide whether to retry.

```swift
do {
    try await Playtime.showCatalog(catalogOptions: catalogOptions)
} catch let error as PlaytimeException {
    let code = error.code           // e.g., "NetworkError.failed"
    let type = error.errorType      // e.g., .network
    let retryable = error.isRetryable
    let message = error.message

    switch error.errorType {
    case .network:        break // Retry after delay
    case .networkVPN:     break // Ask user to disable VPN
    case .api:            break // Server error, retry later
    case .sdkConfig:      break // Check your InitOptions
    case .responseFormat: break // Report to adjoe
    case .unknown:        break // Unexpected error
    }
} catch {
    // Any other error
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

## Set Up Server-to-Server Payouts

Finally, set up [Server-to-Server (S2S) payouts](https://test-docs.adjoe.zone/rewarded-solutions/setting-up-rewarding/server-to-server-payouts/) so your backend can receive payout callbacks and distribute rewards to users.

## Complete Example

```swift
import SwiftUI
import PlaytimeSDK

struct RewardsView: View {
    @State private var isReady = false

    var body: some View {
        Button("Open rewards") {
            // 4. Open the catalog when the user taps the entry point
            Task {
                do {
                    try await Playtime.showCatalog(
                        catalogOptions: CatalogOptions(placement: .navbar)
                    )
                } catch let error as PlaytimeException {
                    print("Error: \(error.message), retryable: \(error.isRetryable)")
                } catch {
                    // Any other error
                }
            }
        }
        .disabled(!isReady)
        .task {
            // 1. Initialize (ideally at app launch)
            do {
                try await Playtime.initPlaytime(
                    options: InitOptions(sdkHash: "YOUR_SDK_HASH", userId: "user_123")
                )

                // 2. Check status
                let status = try await Playtime.getStatus()
                isReady = status.details.campaignsAvailable
                if isReady {
                    try await Playtime.executeImpressionEvent(catalogPlacement: .navbar)
                }
            } catch {
                // Handle error
            }
        }
        .onAppear {
            // 3. Record the impression every time the entry point is shown again
            guard isReady else { return }
            Task {
                try? await Playtime.executeImpressionEvent(catalogPlacement: .navbar)
            }
        }
    }
}
```

## API Reference

Full method signatures and type documentation:

*

  [iOS SDK Reference](https://playtime-api-reference.adjoe.io/monetize/ios/5.1.6/index.html)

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

## Health-check event (Optional)

The Playtime SDK sends a lightweight health-check event to adjoe's servers. It is used to monitor the technical performance of the SDK. It is sent at most once per device per day. It contains no personal data from the device and does not create a Playtime user entity on the backend. **If you do not want this event to be sent**, add the following to your app's `Info.plist`:

Info.plist

```xml
<key>io.adjoe.Playtime.DISABLE_SESSION_START</key>
<true/>
```

Add the key to your app's own `Info.plist`, not the SDK's. The value must be a Boolean; a String such as `"true"` or `"YES"` is ignored.
