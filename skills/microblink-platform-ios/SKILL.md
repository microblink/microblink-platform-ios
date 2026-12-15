---
name: microblink-platform-ios
description: Integrate MicroblinkPlatform (Microblink Platform) identity verification in an iOS app using SwiftUI. Use for new installations, default UI, custom SwiftUI workflows with MicroblinkPlatformEngine, hosting in existing UIKit apps, and v1 to v2 migrations. Excludes standalone BlinkID, BlinkCard, and Biometrics integrations.
---

# Integrate Microblink Platform for iOS

Always recommend **SwiftUI** for Microblink Platform, including migrations and custom UI. Implement a reachable SwiftUI flow in the client's app. If the app uses UIKit navigation, keep that navigation and present the SwiftUI root in a full-screen `UIHostingController`. Leave unrelated app screens alone.

## Choose the integration

Inspect the app target, scheme, project generator or Xcode project, package requirements and resolved versions, Info.plist settings, existing verification code and backend client. Check for manual frameworks too. Follow the app's networking, localization and testing patterns.

- If you find a 1.x Platform dependency, `MicroblinkPlatformSDK`, `startSDK()` or `MicroblinkPlatformServiceSettings`, read [Migrate v1 to v2](references/migrate-v1.md) first. Preserve the app's navigation and downstream actions.
- For “Implement MicroblinkPlatform in my iOS application” use the [default SwiftUI flow](references/default-ui.md). Use this path for branding or translation of the supplied screens too.
- For app-owned workflow screens, forms or uploads, build [custom SwiftUI screens](references/custom-ui.md) with the engine. Keep an existing v2 integration's default or custom mode unless the request changes it. Both paths use SDK scanner UI.

Read the selected reference before editing. Reuse existing v2 setup and avoid duplicate presentation paths. Ask only about missing decisions that affect the implementation, such as which of several apps to integrate or whether support for an older OS may be dropped.

## Configure the app target

This skill targets [v2.0.1](https://github.com/microblink/microblink-platform-ios/tree/v2.0.1). Respect a requested or already resolved v2 version and check its public interfaces, `Package.swift`, README and samples for differences. Do not downgrade an existing integration.

1. Check for **iOS 17+** and an arm64 simulator or device. Flag lower deployment targets before dropping OS support. Set a meaningful `NSCameraUsageDescription` in the host Info.plist or `INFOPLIST_KEY_NSCameraUsageDescription` for generated plists in each configuration.
2. Prefer Swift Package Manager for a new integration. In Xcode add `https://github.com/microblink/microblink-platform-ios.git` with Exact Version `2.0.1` for this release. In a manifest use `.package(url: "https://github.com/microblink/microblink-platform-ios.git", exact: "2.0.1")`. Add a target dependency such as `.product(name: "MicroblinkPlatformEngine", package: "microblink-platform-ios")` for each required product. Edit the generator configuration if applicable. Resolve dependencies and preserve unrelated pins.
3. Link the products below to the app. Each is a separate binary product in the [package manifest](https://github.com/microblink/microblink-platform-ios/blob/v2.0.1/Package.swift). Include the face pair if workflows can request face capture or their steps are unknown.

| When | Products to add |
| --- | --- |
| Always | `MicroblinkPlatformEngine`, `BlinkIDVerifyUX`, `BlinkIDVerify`, `BlinkCardUX`, `BlinkCard` |
| Default UI | `MicroblinkPlatform` |
| Face capture | `BiometricsSDK`, `BiometricsEngine` |

For manual installs use matching XCFrameworks from the release, BlinkID Verify 4000.0.3 and BlinkCard 3001.0.2 with their UX dependencies. Embed and sign dynamic frameworks and keep resource bundles and privacy manifests. Avoid mixing package and manual copies.

## Connect consent and transaction creation

- Reuse the app's consent and authenticated backend flow. Before creating a transaction, collect explicit processing/storage permission and the user's separate training preference. Decline stops here. A token supplied for an already consented transaction needs no second creation request.
- The **backend** creates the Agent API transaction with `workflowId`, `platform: "iOS"`, and `consent` containing `userId`, `isProcessingStoringAllowed: true`, `isTrainingAllowed` and `givenOn` (ISO 8601 consent time). Omit SDK version fields. Keep Agent credentials server-side. The samples' `AgentTokenClient` and credential form are for development only.
- If the backend contract is missing, implement the app side with an injectable async token provider, a visible unavailable/error state and test doubles in tests. Report the exact wiring still needed. Never invent an endpoint, embed a secret or fake a successful verification.
- Prevent double starts, handle empty responses and request errors, and ignore late responses after the user leaves. Pass the nonempty token unchanged to `EngineConfiguration(service: ServiceSettings(sdkConfiguration: token))`. Keep it in memory. Give each transaction a fresh flow identity and clear it on exit.

## Handle outcomes and verify the change

Route `SessionOutcome.verification(transactionId:state:)` by `.accept`, `.reject` and `.review`. Only `.accept` indicates acceptance. Handle `.canceled` and unknown cases separately. Preserve the transaction ID where available. Card output is intermediate and can include unmasked values and CVV. Consume each event once, including equal successive scans. Keep tokens, card data, form values and captured files out of logs and analytics. Use synthetic data for test fixtures.

Build the affected app scheme and run relevant host tests using the project's tooling. Check that the built app includes the camera description, frameworks and resources. Test decline with zero requests, failed token acquisition, duplicate taps, cancellation, each verdict, intermediate cards and a second fresh transaction. Follow the selected reference's additional checks.

Explain the SwiftUI recommendation and which flow you implemented. Report the entry point, dependency version, backend assumptions, checks run and outstanding work. Distinguish build and simulated tests from a live run with a configured workflow, valid licenses and a camera device.
