# Upgrade v1 to v2 with SwiftUI

Recommend the native SwiftUI flow even when v1 launches from UIKit. Trace one existing launch through its wrapper, delegate, dismissal and downstream app actions. Record how the app handles consent, workflow selection, correlation, cancellation, all three verdicts, card output, branding and translations. Migrate those callers in place. The [v2 transition guide](https://github.com/microblink/microblink-platform-ios/blob/v2.0.0/TransitionGuide.md#v200) has side-by-side examples.

## Check compatibility before replacing startup

1. v1 supported iOS 16. v2 requires iOS 17. Surface any conflict with the app's supported OS range. Check all consuming targets and configurations.
2. Update the existing package reference, including older `github.com/MicroblinkPlatform/microblink-platform-ios` URLs, to the repository and v2 products in [the integration skill](../SKILL.md). Replace manual binaries together if used. Remove obsolete Platform copies, link/embed entries and search paths. Remove `IDLiveFaceCamera`, `IDLiveFaceDetection` and `IDLiveFaceIAD` where only v1 used them. Face workflows now need both Biometrics products. Keep unrelated consumers intact.
3. Confirm the backend can create consented v2 transactions for a compatible workflow. Startup rejects an explicitly older workflow major/minor, ignoring patch. Equal, newer or missing versions pass this check. On incompatibility, request a workflow update and then a fresh transaction. Never modify the token or loop over the same token.

## Move the v1 responsibilities

| Find in the app | Replace with |
| --- | --- |
| `MicroblinkPlatformConsent`, SDK consent screen, `.consentDenied` | Host consent before transaction creation. Preserve the user's choices and handle decline locally, even if v1 previously presented consent for the app. |
| `MicroblinkPlatformServiceSettings`, proxy URL, `authProviderHost`, `getWorkflowInfo`, `startTransaction`, `cancelWorkflow` | Authenticated host backend call returning `sdkConfiguration`. Move workflow selection, headers and correlation to that integration as appropriate. The v2 SDK accepts no proxy URL, `additionalRequestHeaders` or `correlationId` startup arguments. |
| `MicroblinkPlatformSDK(serviceSettings:delegate:)`, `startSDK()`, `MicroblinkPlatformSDKDelegate` | Use the [default SwiftUI flow](default-ui.md) or, if requested, [custom SwiftUI screens](custom-ui.md). Remove obsolete `UIViewControllerRepresentable` and coordinator code. Bridge an existing UIKit presenter to the SwiftUI root with `UIHostingController`. |
| UIKit theme values | Configure the theme on the main actor before presentation. Convert `UIColor`, `UIFont`, `UIImage` to SwiftUI `Color`, `Font`, `Image`. Preserve localization overrides and migrate scanner styling separately. |

## Keep app callbacks working

Translate the delegate at the app boundary. For custom UI derive the equivalent app callbacks from the session and result handling in the custom guide.

| v1 | v2 default UI |
| --- | --- |
| `microblinkPlatformSDKDidFinish`, `result.status`, `MicroblinkPlatformResultStatus` | `.finished(let result)` → `result.outcome` → `.verification(let id, let state)` or `.canceled(let outcome)`. Map each `VerificationState` explicitly. `result.transactionId` is now optional. |
| `microblinkPlatformSDKDidClose`, `cancelState.cancelReason`, `MicroblinkPlatformCancelReason` | `.canceled(let state)` → `state.reason` of type `CancelReason` and optional `state.transactionId`. Support `.userCanceled` and `.unsupportedWorkflowVersion`. |
| `microblinkPlatformSDKDidFinishCardScanStep`, `MicroblinkPlatformResultCardScanResult` | `.cardScanned(let card)` → `CardScanResult`. Check `isCardNumberValid` and unwrap `cardNumber` safely. `owner`, `expiryDate` (`MM/yyyy`) and `cvv` are optional. Keep the flow open. |

Search the app, tests and build definitions again for the old types, package pins and proxy settings. In Xcode projects check both the target's package product dependencies and its Link Binary With Libraries phase. Older projects can have duplicate or orphaned entries. Keep one reference per required product per consuming target.

Verify existing navigation and callbacks run exactly once, including decline before startup, incompatible workflow, cancellation without an ID, review, and a card followed by another step. Report any remaining backend or workflow rollout dependency.
