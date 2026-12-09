# Quick-Start Custom UI

Quick-Start Custom UI lets you embed native campaign placements while adjoe handles the detail screen, install flow, and reward tracking. Fetch campaigns, show them in your UI, and open adjoe's managed views when users tap.

> **Danger: Premium Feature**
>
> Playtime Studio is a premium feature available by agreement with your adjoe Account Manager.
> Contact your AM to enable Studio and obtain your iOS SDK hash.

### Why Quick-Start Custom UI?

Campaigns are ranked by **eCPM**, so the highest-earning games appear first. Publishers who embed campaign cards alongside an Installed Games section see higher engagement and retention — users interact with games directly in your app's UI rather than switching to a separate offerwall.

    ![Game shelf without promotion](/img/playtime-studio/integration/game-shelf-no-promotion.png)

      Campaign Cards

    ![Campaign detail view managed by adjoe](/img/playtime-studio/integration/detail-view-hero.png)

      Detail View (managed by adjoe)

    ![Installed apps section](/img/playtime-studio/integration/installed-app-completed.png)

      Installed Games

---

## Initialize the SDK

> **Info: Initialization behavior**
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

do {
    try await Playtime.initPlaytime(
        options: InitOptions(
            sdkHash: "YOUR_SDK_HASH",
            userId: "user_123"
        )
    )
} catch let error as PlaytimeException {
    // Present or log the initialization error.
} catch {
    // Any other error
}
```

### InitOptions parameters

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

## Manage TOS Consent

Before using Studio, incorporate adjoe's Terms of Service into your own terms and ask the user
to accept those terms through explicit input. Never infer consent or submit acceptance
automatically. Campaigns remain unavailable until you report the user's acceptance with
`updateTosConsent`. If the user later withdraws consent, report the withdrawal with the same
method.

```swift
try await PlaytimeStudio.updateTosConsent(action: .accept)
// Later, if needed:
try await PlaytimeStudio.updateTosConsent(action: .withdraw)
```

## Get SDK Campaigns or Offer API Campaigns

Build campaign cards from [SDK Models](sdk-models.md). For a full publisher-built experience,
see the [Advanced Custom UI Visual Guide](custom-ui/visual-guide.md). Preserve the returned
order and pass unmodified campaign objects to later SDK calls.

Fetch campaigns, render them as cards, report the default impression when visible, and open
the managed detail view on tap.

**Option A: Get Campaigns with the SDK**

Check status first, then fetch campaigns:

```swift
let status = try await Playtime.getStatus()
guard status.details.campaignsAvailable else {
    // Use campaignsState to decide which unavailable state to show.
    return
}

let response = try await PlaytimeStudio.getCampaigns(
    campaignOptions: CampaignOptions(
        placement: .navbar,
        category: .gaming,
        displayFormat: .carousel
    )
)
let campaigns = response.campaigns
// Render the campaigns in this order.
```

Measure each card and the scroll-view viewport with `GeometryReader` and calculate their
intersection area. When the entire card is visible, invoke the tracking call once per campaign.

```swift
func onCampaignFullyVisible(_ campaign: PlaytimeCampaign) async {
    do {
        try await PlaytimeStudio.executeCampaignImpression(
            campaign: campaign,
            impressionType: .default
        )
    } catch {
        // Handle the error.
    }
}
```

Open the managed campaign details when the user taps the card:

```swift
func onCampaignTapped(_ campaign: PlaytimeCampaign) async {
    do {
        try await PlaytimeStudio.showCampaignDetails(campaign: campaign)
    } catch {
        // Handle the error.
    }
}
```

For SwiftUI examples of campaign cards, see [Build the Components](custom-ui/build-components-ios.md).

**Option B: Get Campaigns with the Offer API**

Fetch campaigns from the Offer API on your backend. You can build cards directly from its
response or call `getOfferDetails` to enrich them with SDK model data. In both cases, retain each
offer's token and app ID and use the offer-specific tracking and managed-detail methods. Keep
Offer API credentials on your server. An SDK status check is not needed for this route because
the Offer API handles eligibility.

**Integration Steps:**

1. Fetch campaigns from the Offer API on your backend
2. Retain `token` and `appID` while optionally enriching cards with `getOfferDetails`
3. Call `executeOfferImpression(token:appID:)` when the entire card is visible in the viewport
4. Call `showOfferDetails(token:appID:)` when a user taps a card

```swift
// Model decoded from your backend's Offer API response.
struct OfferAPIItem {
    let appID: String
    let appName: String
    let coins: Int
    let iconURL: String
    let token: String
}

struct EnrichedOffer {
    let offer: OfferAPIItem
    let campaign: PlaytimeCampaign
}

let offers: [OfferAPIItem] = fetchRankedOffersFromBackend()
let response = try await PlaytimeStudio.getOfferDetails(
    tokens: offers.map { $0.token },
    campaignOptions: CampaignOptions(
        placement: .navbar,
        displayFormat: .carousel
    )
)
// Match by token: the response can omit or reorder offers.
let offersByToken = Dictionary(offers.map { ($0.token, $0) }, uniquingKeysWith: { first, _ in first })
let enrichedOffers = response.campaigns.compactMap { campaign in
    offersByToken[campaign.token].map { offer in
        EnrichedOffer(offer: offer, campaign: campaign)
    }
}
// Render SDK fields from campaign, but retain offer.token and offer.appID.
```

The calls below are conceptual: connect them to a viewport observer that reports when the
entire card is visible. Do not send the impression before that point.

```swift
func onOfferFullyVisible(_ offer: OfferAPIItem) async {
    do {
        try await PlaytimeStudio.executeOfferImpression(token: offer.token, appID: offer.appID)
    } catch {
        // Handle the error.
    }
}

func onOfferTapped(_ offer: OfferAPIItem) async {
    do {
        try await PlaytimeStudio.showOfferDetails(token: offer.token, appID: offer.appID)
    } catch {
        // Handle the error.
    }
}
```

→ See the [Offer API](offer-api.md) page for REST API details.

The `.default` campaign impression, or `executeOfferImpression` for an Offer API card, must run
after retrieval when the entire card is visible in the viewport. The SDK handles deduplication.

`showCampaignDetails` and `showOfferDetails` open managed details and report the
`.engaged` impression automatically. Do not report a manual engaged impression for these flows.

### Campaign Card Fields

Use these fields to build a campaign card like the ones above. Show a placeholder when an
optional value is `nil`, and use your app's own currency name for rewards.

| Card element                       | Field                                    | Type      | Notes                                                |
| ---------------------------------- | ---------------------------------------- | --------- | ---------------------------------------------------- |
| App icon                           | `iconImage`                              | `String?` | Show a placeholder when it is `nil`.                 |
| App name                           | `appName`                                | `String`  |                                                      |
| Reward ("Up to 1,683 Points")      | `eventConfig.totalCoinsPossible`         | `Int?`    | Already includes an active promotion.                |
| Original reward (strikethrough)    | `eventConfig.totalOriginalCoinsPossible` | `Int?`    | Show only while a promotion is active.               |
| Promotion badge ("2X Rewards")     | `promotion.boostFactor`                  | `Float?`  | Do not multiply the rewards by it again.             |
| Promotion countdown ("1d 2h left") | `promotion.endTime`                      | `String?` | ISO 8601 timestamp.                                  |
| Artwork for larger cards           | `image.landscape`                        | `String?` | Optional. Fall back to `iconImage` when it is `nil`. |

For every campaign field, see [SDK Models](sdk-models.md).

### Promotions

    ![Game shelf without promotion](/img/playtime-studio/integration/game-shelf-no-promotion.png)

      Without promotion

    ![Game shelf with promotion showing strikethrough](/img/playtime-studio/integration/game-shelf-with-promotion.png)

      With promotion (strikethrough rewards)

When a promotion is active, compare the reward totals to show the original amount with a
strikethrough. Promotion metadata belongs to `campaign.promotion`:

- `campaign.eventConfig?.totalCoinsPossible` — Boosted reward amount (already multiplied)
- `campaign.eventConfig?.totalOriginalCoinsPossible` — Original amount (show with strikethrough)
- `campaign.promotion?.boostFactor` — Multiplier (e.g., 2 = double rewards)
- `campaign.promotion?.endTime` — Promotion end timestamp

### CampaignOptions and InstalledCampaignOptions

| Parameter       | Type               | Required | Default   | Description                                                                                                          |
| --------------- | ------------------ | -------- | --------- | -------------------------------------------------------------------------------------------------------------------- |
| `placement`     | `StudioPlacement`  | No       | `nil`     | Where campaigns are displayed. Use a predefined value or `.custom("value")`.                                         |
| `category`      | `AppCategory`      | No       | `.gaming` | If omitted, the SDK uses the gaming category. Specify `.nonGaming` or `.both` to request another category selection. |
| `displayFormat` | `DisplayFormat`    | No       | `nil`     | How campaigns are visually presented through your custom UI. Use a predefined value or `.custom("value")`.           |
| `promotionTag`  | `String`           | No       | `nil`     | Tag for user-level promotions. See [User Level Promos](https://test-docs.adjoe.zone/rewarded-solutions/sdks/studio/resources/user-level-promos).                           |
| `metadata`      | `PlaytimeMetadata` | No       | `nil`     | Two optional free-form strings, `metadata1` and `metadata2`, that the SDK sends to adjoe with the campaign request.  |

See [StudioPlacement, DisplayFormat, and AppCategory](../api-reference.md#option-values) for every predefined value and custom-value syntax. `PlaytimeMetadata` contains optional `metadata1` and `metadata2` strings returned in S2S payouts.

## Open Installed Games

Open adjoe's managed installed-campaigns view so users can see active games, progress, and
rewards.

Call `showInstalledCampaigns()` from your "My Games" or installed-games entry point.

    ![Installed apps section](/img/playtime-studio/integration/installed-app-completed.png)

```swift
Button("My Games") {
    Task {
        try? await PlaytimeStudio.showInstalledCampaigns()
    }
}
```

The managed view owns installed-campaign rendering and opening. If you additionally need a
compact count or preview in your placement, `getInstalledCampaigns` is available; use
`eventConfig.totalCoinsCollected` and `eventConfig.totalCoinsPossible` for totals, refresh on resume, and still route the
main installed-games action to `showInstalledCampaigns`.

```swift
let response = try await PlaytimeStudio.getInstalledCampaigns(
    options: InstalledCampaignOptions(category: .gaming)
)
let installedCampaigns = response.campaigns
```

### InstalledCampaignOptions

| Parameter  | Type          | Required | Default   | Description                                                                                                          |
| ---------- | ------------- | -------- | --------- | -------------------------------------------------------------------------------------------------------------------- |
| `category` | `AppCategory` | No       | `.gaming` | If omitted, the SDK uses the gaming category. Specify `.nonGaming` or `.both` to request another category selection. |

## Open Chatbot (Optional)

Open the adjoe chatbot for support related to a campaign.

```swift
try await PlaytimeStudio.openChatbot(campaign: campaign)
```

## Handle Status and Errors

Use `getStatus` before SDK campaign retrieval and whenever the UI needs to explain campaign
availability.

```swift
do {
    let status = try await Playtime.getStatus()

    if status.isInitialized && status.details.campaignsAvailable {
        // Campaigns can be requested and displayed.
    } else {
        // campaignsState is a list; it can hold more than one reason.
        let states = status.details.campaignsState
        if states.contains(.blocked) || states.contains(.vpnDetected) || states.contains(.geoMismatch) {
            // Show an appropriate unavailable state.
        }
    }
} catch let error as PlaytimeException {
    // Handle the typed SDK error.
} catch {
    // Handle any other error.
}
```

| Campaign state | Meaning                                              |
| -------------- | ---------------------------------------------------- |
| `.ready`       | Campaigns are available                              |
| `.blocked`     | The user cannot receive campaigns                    |
| `.vpnDetected` | Campaigns are unavailable while a VPN is detected    |
| `.geoMismatch` | The user's location does not match the target region |

## Set Up Server-to-Server Payouts

Finally, set up [Server-to-Server (S2S) payouts](https://test-docs.adjoe.zone/rewarded-solutions/setting-up-rewarding/server-to-server-payouts) so your backend can receive payout callbacks and distribute rewards to users.
