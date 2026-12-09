# Quick-Start Custom UI

Quick-Start Custom UI combines your React Native campaign placements with adjoe-managed campaign,
offer, and installed-campaign views. The React Native v5 bridge exposes Promise-based methods;
await each operation and handle rejected Promises.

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

---

## Initialize the SDK

Complete [React Native setup](../../getting-started-react-native.md), then initialize with the SDK
hash for the current platform. Never use the Android hash in an iOS build or the iOS hash in an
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

```tsx
import Playtime, { PlaytimeStudio } from '@adjoe/react-native-adjoe-sdk';

await Playtime.initPlaytime({
  sdkHash: 'YOUR_PLATFORM_SDK_HASH',
  userId: 'user_123',
});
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

```tsx
import { TosConsentAction } from '@adjoe/react-native-adjoe-sdk';

await PlaytimeStudio.updateTosConsent(TosConsentAction.ACCEPT);

// If the user later withdraws consent:
await PlaytimeStudio.updateTosConsent(TosConsentAction.WITHDRAW);
```

## Request Usage Permission (Android Only)

Android usage access enables time-based campaigns and play-duration measurement. Request it
after clear user intent and guard the Android-only API. iOS has no usage-access prompt and does
not support Android time-based rewards.

```tsx
import { Platform } from 'react-native';

if (Platform.OS === 'android') {
  const status = await Playtime.getStatus();
  if (!status.isUsagePermissionAccepted) {
    await PlaytimeStudio.showPermissionsPrompt();
  }
}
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

```tsx
import {
  AppCategory,
  StudioPlacement,
  type CampaignOptions,
} from '@adjoe/react-native-adjoe-sdk';

const status = await Playtime.getStatus();
if (!status.details.campaignsAvailable) {
  // Do not render the placement. Inspect campaignsState for the reason.
  return;
}

const campaignOptions: CampaignOptions = {
  placement: StudioPlacement.Navbar,
  category: AppCategory.GAMING,
};
const response = await PlaytimeStudio.getCampaigns(campaignOptions);
const campaigns = response.campaigns;
// Render the campaigns in this order.
```

When your viewport observer reports that the entire card is visible, invoke the tracking call
once per campaign.

```tsx
import {
  PlaytimeImpressionType,
  type PlaytimeCampaign,
} from '@adjoe/react-native-adjoe-sdk';

async function onCampaignFullyVisible(campaign: PlaytimeCampaign) {
  await PlaytimeStudio.executeCampaignImpression(
    campaign,
    PlaytimeImpressionType.DEFAULT,
  );
}
```

Open the managed campaign details when the user taps the card:

```tsx
async function onCampaignTapped(campaign: PlaytimeCampaign) {
  await PlaytimeStudio.showCampaignDetails(campaign);
}
```

**Option B: Get Campaigns with the Offer API**

Fetch campaigns from the Offer API on your backend. You can build cards directly from its
response or call `getOfferDetails` to enrich them with SDK model data. In both cases, retain each
offer's token and app ID and use the offer-specific tracking and managed-detail methods. Keep
Offer API credentials on your server. An SDK status check is not needed for this route because
the Offer API handles eligibility.

**Integration Steps:**

1. Fetch campaigns from the Offer API on your backend
2. Retain `token` and `appID` while optionally enriching cards with `getOfferDetails`
3. Call `executeOfferImpression(token, appID)` when the entire card is visible in the viewport
4. Call `showOfferDetails(token, appID)` when a user taps a card

```tsx
// Offer token and app ID from your backend's Offer API response.
const offer = { token: 'token_from_offer_api', appID: 'app_id_from_offer_api' };
const response = await PlaytimeStudio.getOfferDetails([offer.token], {
  category: AppCategory.GAMING,
});
const campaigns = response.campaigns;
// Match each campaign to its offer by token. Keep the offer's token and app ID.
```

The calls below are conceptual: connect them to a viewport observer that reports when the
entire card is visible. Do not send the impression before that point.

```tsx
async function onOfferFullyVisible(offer: { token: string; appID: string }) {
  await PlaytimeStudio.executeOfferImpression(offer.token, offer.appID);
}

async function onOfferTapped(offer: { token: string; appID: string }) {
  await PlaytimeStudio.showOfferDetails(offer.token, offer.appID);
}
```

→ See the [Offer API](offer-api.md) page for REST API details.

The `PlaytimeImpressionType.DEFAULT` campaign impression, or `executeOfferImpression` for an Offer API card, must run
after retrieval when the entire card is visible in the viewport. The SDK handles deduplication.

`showCampaignDetails` and `showOfferDetails` open managed details and report the
`ENGAGED` impression automatically. Do not report a manual engaged impression for these flows.

### Campaign Card Fields

Use these fields to build a campaign card like the ones above. Show a placeholder when an
optional value is `null`, and use your app's own currency name for rewards.

| Card element                       | Field                                    | Type             | Notes                                                 |
| ---------------------------------- | ---------------------------------------- | ---------------- | ----------------------------------------------------- |
| App icon                           | `iconImage`                              | `string \| null` | Show a placeholder when it is `null`.                 |
| App name                           | `appName`                                | `string`         |                                                       |
| Reward ("Up to 1,683 Points")      | `eventConfig.totalCoinsPossible`         | `number \| null` | Already includes an active promotion.                 |
| Original reward (strikethrough)    | `eventConfig.totalOriginalCoinsPossible` | `number \| null` | Show only while a promotion is active.                |
| Promotion badge ("2X Rewards")     | `promotion.boostFactor`                  | `number \| null` | Do not multiply the rewards by it again.              |
| Promotion countdown ("1d 2h left") | `promotion.endTime`                      | `string \| null` | ISO 8601 timestamp.                                   |
| Artwork for larger cards           | `image.landscape`                        | `string \| null` | Optional. Fall back to `iconImage` when it is `null`. |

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

### CampaignOptions

| Parameter       | Type                       | Required | Default              | Description                                                                                                         |
| --------------- | -------------------------- | -------- | -------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `placement`     | `StudioPlacement \| null`  | No       | `null`               | Where campaigns are displayed. Use a predefined `StudioPlacement` value or a custom string.                         |
| `category`      | `AppCategory`              | No       | `AppCategory.GAMING` | If omitted, the SDK uses the gaming category. Specify `NON_GAMING` or `BOTH` to request another category selection. |
| `displayFormat` | `DisplayFormat \| null`    | No       | `null`               | How campaigns are visually presented through your custom UI. Use a predefined value or custom string.               |
| `promotionTag`  | `string \| null`           | No       | `null`               | Tag used to filter campaigns by promotion.                                                                          |
| `metadata`      | `PlaytimeMetadata \| null` | No       | `null`               | Request metadata returned in S2S payouts. Contains optional `metadata1` and `metadata2` strings.                    |

See [StudioPlacement, DisplayFormat, and AppCategory](../api-reference.md#option-values) for every predefined value. Any other placement or display-format string is treated as custom.

## Open Installed Games

Open adjoe's managed installed-campaigns view so users can see active games, progress, and
rewards.

Call `showInstalledCampaigns()` from your "My Games" or installed-games entry point.

    ![Installed apps section](/img/playtime-studio/integration/installed-app-completed.png)

```tsx
await PlaytimeStudio.showInstalledCampaigns();
```

The managed view owns installed-campaign rendering and opening. If you additionally need a
compact count or preview in your placement, `getInstalledCampaigns` is available; use
`eventConfig.totalCoinsCollected` and `eventConfig.totalCoinsPossible` for totals, refresh on resume, and still route the
main installed-games action to `showInstalledCampaigns`.

```tsx
const response = await PlaytimeStudio.getInstalledCampaigns({
  category: AppCategory.GAMING,
});
const installedCampaigns = response.campaigns;
```

### InstalledCampaignOptions

| Parameter  | Type          | Required | Default              | Description                                                                                                         |
| ---------- | ------------- | -------- | -------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `category` | `AppCategory` | No       | `AppCategory.GAMING` | If omitted, the SDK uses the gaming category. Specify `NON_GAMING` or `BOTH` to request another category selection. |

## Open Chatbot (Optional)

Open support for a campaign, or omit the campaign for general support:

```tsx
await PlaytimeStudio.openChatbot(campaign);
await PlaytimeStudio.openChatbot();
```

## Check Status and Handle Errors

Use `details.campaignsAvailable` as the primary signal for whether to show SDK campaigns.

```tsx
const status = await Playtime.getStatus();

if (status.isInitialized && status.details.campaignsAvailable) {
  // Campaigns can be shown.
}
```

`PlaytimeStatus` describes the SDK state and whether campaigns are available for the user.

| Field                        | Type                           | Description                                              |
| ---------------------------- | ------------------------------ | -------------------------------------------------------- |
| `version`                    | `string`                       | SDK version string.                                      |
| `isInitialized`              | `boolean`                      | Whether `initPlaytime` completed successfully.           |
| `userId`                     | `string \| null \| undefined`  | User ID passed in `InitOptions`.                         |
| `isTosAccepted`              | `boolean`                      | Whether the user accepted the Terms of Service.          |
| `isUsagePermissionAccepted`  | `boolean \| null \| undefined` | Android usage-access state. The field is omitted on iOS. |
| `details.isFraud`            | `boolean`                      | Whether the user is flagged as potentially fraudulent.   |
| `details.campaignsAvailable` | `boolean`                      | Primary signal for whether to show campaigns.            |
| `details.campaignsState`     | `PlaytimeCampaignsState[]`     | Reasons campaigns are unavailable.                       |
| `details.testGroup`          | `number \| null \| undefined`  | A/B test group identifier.                               |

Use the numeric enum constants when checking campaign states:

```ts
status.details.campaignsState.includes(PlaytimeCampaignsState.VPN_DETECTED);
```

Available values are `READY`, `BLOCKED`, `VPN_DETECTED`, `GEO_MISMATCH`, and
`NOT_INITIALIZED` on `PlaytimeCampaignsState`.

> **Note: Test users**
>
> Test users can still get campaigns from `getCampaigns()` while `campaignsAvailable` is `false`, for example in a blocked or mismatched country. This happens only for test users. For real users, `campaignsAvailable` is reliable.

> **Warning**
>
> The `isFraud` flag is informational. Do not hide campaigns based on it; the SDK manages the
> experience for flagged users.

All SDK methods return Promises and can reject with a structured `PlaytimeException`. Use
`isRetryable` to decide whether to retry and retain the categorized error for diagnostics.

```tsx
import { isPlaytimeException } from '@adjoe/react-native-adjoe-sdk';

try {
  const response = await PlaytimeStudio.getCampaigns(campaignOptions);
  const campaigns = response.campaigns;
} catch (error: unknown) {
  if (isPlaytimeException(error)) {
    console.warn(error.code, error.errorType, error.isRetryable, error.message);
  }
}
```

All SDK methods can reject with a `PlaytimeException` containing these fields:

| Field         | Type                | Description                                  |
| ------------- | ------------------- | -------------------------------------------- |
| `code`        | `string \| null`    | Native error identifier when available.      |
| `errorType`   | `PlaytimeErrorType` | Categorized error type.                      |
| `isRetryable` | `boolean`           | Whether the operation can be safely retried. |
| `message`     | `string`            | Human-readable error description.            |

`PlaytimeErrorType` has the string values `NETWORK`, `NETWORK_VPN`, `API`,
`RESPONSE_FORMAT`, `SDK_CONFIG`, and `UNKNOWN`. Use `isPlaytimeException(error)` before reading
these fields from a caught `unknown` value.

## Set Up Server-to-Server Payouts

Finally, set up [Server-to-Server (S2S) payouts](https://test-docs.adjoe.zone/rewarded-solutions/setting-up-rewarding/server-to-server-payouts) so your backend can receive payout callbacks and distribute rewards to users.
