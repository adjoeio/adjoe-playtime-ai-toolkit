# Quick-Start Custom UI

Quick-Start Custom UI combines your Unity campaign placements with adjoe-managed campaign,
offer, and installed-campaign views. The v5 methods are asynchronous and report through
`onSuccess` and `onError` callbacks that run on the Unity main thread.

> **Danger: Premium Feature**
>
> Playtime Studio is a premium feature available by agreement with your adjoe Account Manager.
> Contact your AM to enable Studio and obtain separate Android and iOS SDK hashes.

### Why Quick-Start Custom UI?

Campaigns are ranked by **eCPM**, so the highest-earning games appear first. Publishers who embed campaign cards alongside an Installed Games section see higher engagement and retention — users interact with games directly in your app's UI rather than switching to a separate offerwall.

    ![Game shelf without promotion](/img/playtime-studio/integration/game-shelf-no-promotion.png)

      Campaign Cards

    ![Campaign detail view managed by adjoe](/img/playtime-studio/integration/detail-view-hero.png)

      Detail View (managed by adjoe)

    ![Installed apps section](/img/playtime-studio/integration/installed-app-completed.png)

      Installed Games

Add the Studio namespace alongside the core namespace:

```csharp
using io.adjoe.sdk;
using io.adjoe.sdk.studio;
```

---

## Initialize the SDK

Complete [Unity setup](../../getting-started-unity.md), then initialize with the SDK hash
for the current platform. Never use the Android hash in an iOS build or the iOS hash in an
Android build.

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

```csharp
InitOptions options = new InitOptions()
    .SetSdkHash("YOUR_PLATFORM_SDK_HASH")
    .SetUserId("user_123");

Playtime.InitPlaytime(
    options,
    () => Debug.Log("Playtime initialized."),
    error => Debug.Log(error.Message));
```

### InitOptions parameters

Build `InitOptions` with the fluent setters. Only `SetSdkHash` is required for the first
initialization.

| Setter              | Type                  | Required | Description                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------- | --------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SetSdkHash`        | `string`              | Yes      | SDK hash from the adjoe dashboard. It must match this app's package name or bundle ID.                                                                                                                                                                                                                                                                                                                                        |
| `SetUserId`         | `string`              | No       | Stable, persistent, non-PII identifier used for reward attribution. It is not required for the first initialization, but initialize again with it before TOS consent or requesting campaigns, and before displaying the Catalog. Generate and persist an ID for anonymous users. Must be a valid UTF-8 string. IDs in other encodings (for example Latin-1) or with invalid characters can cause issues with rewarding users. |
| `SetUserProfile`    | `PlaytimeUserProfile` | No       | Optional targeting information. See the nested fields below.                                                                                                                                                                                                                                                                                                                                                                  |
| `SetExtensions`     | `PlaytimeExtensions`  | No       | Publisher sub-IDs returned in S2S payout callbacks. See the nested fields below.                                                                                                                                                                                                                                                                                                                                              |
| `SetLanguage`       | `string`              | No       | ISO 639-1 language code that overrides the device language for SDK content. When unset, the device locale language is applied.                                                                                                                                                                                                                                                                                                |
| `SetUaNetwork`      | `string`              | No       | User-acquisition network. The backend accepts the first non-null value for this user and does not allow it to be cleared or replaced.                                                                                                                                                                                                                                                                                         |
| `SetUaChannel`      | `string`              | No       | User-acquisition channel, such as `video` or `offerwall`. It has the same first-non-null persistence rule.                                                                                                                                                                                                                                                                                                                    |
| `SetUaCampaignName` | `string`              | No       | User-acquisition campaign name. This replaces v4 `uaSubPublisherEncrypted`; it is sent using that backend field and has the same first-non-null persistence rule.                                                                                                                                                                                                                                                             |

### PlaytimeUserProfile fields

| Setter        | Type             | Required | Description                                                                                 |
| ------------- | ---------------- | -------- | ------------------------------------------------------------------------------------------- |
| `SetGender`   | `PlaytimeGender` | No       | `PlaytimeGender.MALE`, `PlaytimeGender.FEMALE`, or `PlaytimeGender.UNKNOWN`.                |
| `SetBirthday` | `string`         | No       | Birthday used for targeting. Accepts a calendar date (`2002-12-02`) or an ISO 8601 instant. |

### PlaytimeExtensions fields

| Setter                          | Type     | Required | Description                                                 |
| ------------------------------- | -------- | -------- | ----------------------------------------------------------- |
| `SetSubId1` through `SetSubId5` | `string` | No       | Optional publisher values returned in S2S payout callbacks. |

Keep string values URL-safe and do not put PII in user IDs, UA fields, or sub-IDs.

## Manage TOS Consent

Before using Studio, incorporate adjoe's Terms of Service into your own terms and ask the user
to accept those terms through explicit input. Never infer consent or submit acceptance
automatically. Campaigns remain unavailable until you report the user's acceptance with
`updateTosConsent`. If the user later withdraws consent, report the withdrawal with the same
method.

```csharp
PlaytimeStudio.UpdateTosConsent(
    TosConsentAction.ACCEPT,
    () => Debug.Log("Consent accepted."),
    error => Debug.Log(error.Message));

// If the user later withdraws consent:
PlaytimeStudio.UpdateTosConsent(
    TosConsentAction.WITHDRAW,
    () => Debug.Log("Consent withdrawn."),
    error => Debug.Log(error.Message));
```

## Request Usage Permission (Android Only)

Android usage access enables time-based campaigns and play-duration measurement. Request it
after clear user intent and guard the Android-only API. iOS has no usage-access prompt and
does not support Android time-based rewards.

```csharp
#if UNITY_ANDROID
Playtime.GetStatus(
    status =>
    {
        if (status.IsUsagePermissionAccepted != true)
        {
            PlaytimeStudio.ShowPermissionsPrompt(
                () => Debug.Log("Prompt shown."),
                error => Debug.Log(error.Message));
        }
    },
    error => Debug.Log(error.Message));
#endif
```

Users without usage access can still receive other eligible campaign and reward types.

## Get SDK Campaigns or Offer API Campaigns

Build campaign cards from [SDK Models](sdk-models.md). For a full publisher-built experience,
see the [Advanced Custom UI Visual Guide](custom-ui/visual-guide.md). Preserve the returned
order and pass unmodified campaign objects to later SDK calls.

Fetch campaigns, render them as cards, report the default impression when visible, and open
the managed detail view on tap.

**Option A: Get Campaigns with the SDK**

Check status first, then fetch campaigns:

```csharp
Playtime.GetStatus(
    status =>
    {
        if (!status.Details.CampaignsAvailable)
        {
            // Do not render the placement.
            return;
        }

        CampaignOptions options = new CampaignOptions()
            .SetPlacement(StudioPlacement.Navbar)
            .SetCategory(AppCategory.GAMING);

        PlaytimeStudio.GetCampaigns(
            options,
            response =>
            {
                PlaytimeCampaign[] campaigns = response.Campaigns;
                // Render the campaigns in this order.
            },
            error => Debug.Log(error.Message));
    },
    error => Debug.Log(error.Message));
```

When your viewport observer reports that the entire card is visible, invoke the tracking call
once per campaign.

```csharp
void OnCampaignFullyVisible(PlaytimeCampaign campaign)
{
    PlaytimeStudio.ExecuteCampaignImpression(
        campaign,
        PlaytimeImpressionType.DEFAULT,
        () => Debug.Log("Impression recorded."),
        error => Debug.Log(error.Message));
}
```

Open the managed campaign details when the user taps the card:

```csharp
void OnCampaignTapped(PlaytimeCampaign campaign)
{
    PlaytimeStudio.ShowCampaignDetails(
        campaign,
        () => Debug.Log("Details shown."),
        error => Debug.Log(error.Message));
}
```

**Option B: Get Campaigns with the Offer API**

Fetch campaigns from the Offer API on your backend. You can build cards directly from its
response or call `GetOfferDetails` to enrich them with SDK model data. In both cases, retain each
offer's token and app ID and use the offer-specific tracking and managed-detail methods. Keep
Offer API credentials on your server. An SDK status check is not needed for this route because
the Offer API handles eligibility.

**Integration Steps:**

1. Fetch campaigns from the Offer API on your backend
2. Retain `token` and `appId` while optionally enriching cards with `GetOfferDetails`
3. Call `ExecuteOfferImpression` when the entire card is visible in the viewport
4. Call `ShowOfferDetails` when a user taps a card

```csharp
// Offer tokens and app IDs selected on your backend.
CampaignOptions options = new CampaignOptions().SetCategory(AppCategory.GAMING);

PlaytimeStudio.GetOfferDetails(
    new[] { "token_from_offer_api" },
    options,
    response =>
    {
        PlaytimeCampaign[] campaigns = response.Campaigns;
        // Match each campaign to its offer by token. Keep the offer's token and app ID.
    },
    error => Debug.Log(error.Message));
```

The calls below are conceptual: connect them to a viewport observer that reports when the
entire card is visible. Do not send the impression before that point.

```csharp
void OnOfferFullyVisible(string token, string appId)
{
    PlaytimeStudio.ExecuteOfferImpression(
        token,
        appId,
        () => Debug.Log("Impression recorded."),
        error => Debug.Log(error.Message));
}

void OnOfferTapped(string token, string appId)
{
    PlaytimeStudio.ShowOfferDetails(
        token,
        appId,
        () => Debug.Log("Details shown."),
        error => Debug.Log(error.Message));
}
```

→ See the [Offer API](offer-api.md) page for REST API details.

The `PlaytimeImpressionType.DEFAULT` campaign impression, or `ExecuteOfferImpression` for an Offer API card, must run
after retrieval when the entire card is visible in the viewport. The SDK handles deduplication.

`ShowCampaignDetails` and `ShowOfferDetails` open managed details and report the
`ENGAGED` impression automatically. Do not report a manual engaged impression for these flows.

### Campaign Card Fields

Use these fields to build a campaign card like the ones above. Show a placeholder when an
optional value is `null`, and use your app's own currency name for rewards.

| Card element                       | Field                                    | Type      | Notes                                                 |
| ---------------------------------- | ---------------------------------------- | --------- | ----------------------------------------------------- |
| App icon                           | `IconImage`                              | `string?` | Show a placeholder when it is `null`.                 |
| App name                           | `AppName`                                | `string`  |                                                       |
| Reward ("Up to 1,683 Points")      | `EventConfig.TotalCoinsPossible`         | `int?`    | Already includes an active promotion.                 |
| Original reward (strikethrough)    | `EventConfig.TotalOriginalCoinsPossible` | `int?`    | Show only while a promotion is active.                |
| Promotion badge ("2X Rewards")     | `Promotion.BoostFactor`                  | `float?`  | Do not multiply the rewards by it again.              |
| Promotion countdown ("1d 2h left") | `Promotion.EndTime`                      | `string?` | ISO 8601 timestamp.                                   |
| Artwork for larger cards           | `Image.Landscape`                        | `string?` | Optional. Fall back to `IconImage` when it is `null`. |

For every campaign field, see [SDK Models](sdk-models.md).

### Promotions

    ![Game shelf without promotion](/img/playtime-studio/integration/game-shelf-no-promotion.png)

      Without promotion

    ![Game shelf with promotion showing strikethrough](/img/playtime-studio/integration/game-shelf-with-promotion.png)

      With promotion (strikethrough rewards)

When a promotion is active, compare the reward totals to show the original amount with a
strikethrough. Promotion metadata belongs to `campaign.promotion`:

- `campaign.EventConfig?.TotalCoinsPossible` — Boosted reward amount (already multiplied)
- `campaign.EventConfig?.TotalOriginalCoinsPossible` — Original amount (show with strikethrough)
- `campaign.Promotion?.BoostFactor` — Multiplier (e.g., 2 = double rewards)
- `campaign.Promotion?.EndTime` — Promotion end timestamp

### CampaignOptions and InstalledCampaignOptions

### CampaignOptions

Build `CampaignOptions` with the fluent setters. All fields are optional.

| Setter             | Type              | Default              | Description                                                                                                              |
| ------------------ | ----------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `SetPlacement`     | `StudioPlacement` | unset                | Where campaigns are displayed. Use a predefined `StudioPlacement` value or `StudioPlacement.Custom`.                     |
| `SetCategory`      | `AppCategory`     | `AppCategory.GAMING` | If omitted, the SDK uses the gaming category. Pass `AppCategory.NON_GAMING` or `AppCategory.BOTH` for another selection. |
| `SetDisplayFormat` | `DisplayFormat`   | unset                | How campaigns are visually presented through your custom UI. Use a predefined value or `DisplayFormat.Custom`.           |
| `SetPromotionTag`  | `string`          | unset                | Tag used to filter campaigns by promotion.                                                                               |

See [StudioPlacement, DisplayFormat, and AppCategory](../api-reference.md#option-values) for every predefined value. Any other value passed through `Custom` is treated as custom.

## Open Installed Games

Open adjoe's managed installed-campaigns view so users can see active games, progress, and
rewards.

Call `ShowInstalledCampaigns()` from your "My Games" or installed-games entry point.

    ![Installed apps section](/img/playtime-studio/integration/installed-app-completed.png)

```csharp
PlaytimeStudio.ShowInstalledCampaigns(
    () => Debug.Log("Installed view shown."),
    error => Debug.Log(error.Message));
```

The managed view owns installed-campaign rendering and opening. If you additionally need a
compact count or preview in your placement, `GetInstalledCampaigns` is available; use
`EventConfig.TotalCoinsCollected` and `EventConfig.TotalCoinsPossible` for totals, refresh on resume, and still route the
main installed-games action to `ShowInstalledCampaigns`.

```csharp
InstalledCampaignOptions installedOptions = new InstalledCampaignOptions()
    .SetCategory(AppCategory.GAMING);

PlaytimeStudio.GetInstalledCampaigns(
    installedOptions,
    response =>
    {
        PlaytimeCampaign[] installedCampaigns = response.Campaigns;
    },
    error => Debug.Log(error.Message));
```

### InstalledCampaignOptions

| Setter        | Type          | Default              | Description                                                                                                              |
| ------------- | ------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `SetCategory` | `AppCategory` | `AppCategory.GAMING` | If omitted, the SDK uses the gaming category. Pass `AppCategory.NON_GAMING` or `AppCategory.BOTH` for another selection. |

## Open Chatbot (Optional)

Open support for a campaign, or omit the campaign for general support:

```csharp
PlaytimeStudio.OpenChatbot(
    campaign,
    () => Debug.Log("Chatbot opened."),
    error => Debug.Log(error.Message));

PlaytimeStudio.OpenChatbot(
    () => Debug.Log("Chatbot opened."),
    error => Debug.Log(error.Message));
```

## Check Status and Handle Errors

Use `Details.CampaignsAvailable` as the primary signal for whether to show SDK campaigns.

```csharp
Playtime.GetStatus(
    status =>
    {
        if (status.IsInitialized && status.Details.CampaignsAvailable)
        {
            // Campaigns can be shown.
        }
    },
    error => Debug.Log(error.Message));
```

`PlaytimeStatus` describes the SDK state and whether campaigns are available for the user.

| Property                     | Type                       | Description                                            |
| ---------------------------- | -------------------------- | ------------------------------------------------------ |
| `Version`                    | `string`                   | SDK version string.                                    |
| `IsInitialized`              | `bool`                     | Whether `InitPlaytime` completed successfully.         |
| `UserId`                     | `string`                   | User ID passed in `InitOptions`.                       |
| `IsTosAccepted`              | `bool`                     | Whether the user accepted the Terms of Service.        |
| `IsUsagePermissionAccepted`  | `bool?`                    | Android usage-access state. It is `null` on iOS.       |
| `Details.IsFraud`            | `bool`                     | Whether the user is flagged as potentially fraudulent. |
| `Details.CampaignsAvailable` | `bool`                     | Primary signal for whether to show campaigns.          |
| `Details.CampaignsState`     | `PlaytimeCampaignsState[]` | Reasons campaigns are unavailable.                     |
| `Details.TestGroup`          | `int?`                     | A/B test group identifier.                             |

Check campaign states against the `PlaytimeCampaignsState` enum values:

```csharp
Array.IndexOf(status.Details.CampaignsState, PlaytimeCampaignsState.VPN_DETECTED) >= 0;
```

The available values are `READY`, `BLOCKED`, `VPN_DETECTED`, `GEO_MISMATCH`, and
`NOT_INITIALIZED`.

> **Note: Test users**
>
> Test users can still get campaigns from `GetCampaigns()` while `CampaignsAvailable` is `false`, for example in a blocked or mismatched country. This happens only for test users. For real users, `CampaignsAvailable` is reliable.

> **Warning**
>
> The `IsFraud` flag is informational. Do not hide campaigns based on it; the SDK manages the
> experience for flagged users.

Every method reports failures through its `onError` callback with a structured
`PlaytimeException`. Use `IsRetryable` to decide whether to retry and retain the
categorized error for diagnostics.

```csharp
PlaytimeStudio.GetCampaigns(
    options,
    response => { /* ... */ },
    error => Debug.Log($"{error.ErrorType} {error.Code} {error.IsRetryable} {error.Message}"));
```

Every SDK method reports failures through the `onError` callback with a `PlaytimeException`:

| Member        | Type                | Description                                  |
| ------------- | ------------------- | -------------------------------------------- |
| `Code`        | `string`            | Native error identifier when available.      |
| `ErrorType`   | `PlaytimeErrorType` | Categorized error type.                      |
| `IsRetryable` | `bool`              | Whether the operation can be safely retried. |
| `Message`     | `string`            | Human-readable error description.            |

`PlaytimeErrorType` is an enum with the values `NETWORK`, `NETWORK_VPN`, `API`,
`RESPONSE_FORMAT`, `SDK_CONFIG`, and `UNKNOWN`.

```csharp
void OnError(PlaytimeException error)
{
    // Retry only when error.IsRetryable is true.
    Debug.Log($"{error.ErrorType} {error.Code} {error.Message}");
}
```

## Set Up Server-to-Server Payouts

Finally, set up [Server-to-Server (S2S) payouts](https://test-docs.adjoe.zone/rewarded-solutions/setting-up-rewarding/server-to-server-payouts) so your backend can receive payout callbacks and distribute rewards to users.
