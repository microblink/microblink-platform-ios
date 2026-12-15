# Default SwiftUI flow

Recommend the SDK's native SwiftUI view. `MicroblinkPlatform.view(configuration:onEvent:)` owns startup, scanner presentation, workflow screens, retries and result confirmation. Starting an engine session separately would run the transaction twice.

## Present after consent

Adapt this example to the app's router and localization. Put the action on a stable SwiftUI screen after the user has granted processing and storage consent. Supply `createToken` from the app's backend client, capturing the consent details and training choice. If the app already receives a consented transaction token, set the flow from that callback and skip the creation task.

```swift
import MicroblinkPlatform
import MicroblinkPlatformEngine
import SwiftUI

struct VerificationFlow: Identifiable {
    let id = UUID()
    let configuration: EngineConfiguration

    init(token: String) {
        configuration = EngineConfiguration(service: ServiceSettings(sdkConfiguration: token))
    }
}

@MainActor
struct VerificationEntry: View {
    let createToken: () async throws -> String
    let onEvent: (MicroblinkPlatformEvent) -> Void
    @State private var requestID: UUID?
    @State private var flow: VerificationFlow?
    @State private var failedToStart = false

    var body: some View {
        Button("Start verification") { requestID = UUID() }
            .disabled(requestID != nil || flow != nil)
            .task(id: requestID) {
                guard let id = requestID else { return }
                defer { if requestID == id { requestID = nil } }
                do {
                    let token = try await createToken()
                    guard !Task.isCancelled, requestID == id else { return }
                    guard !token.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty else {
                        failedToStart = true
                        return
                    }
                    flow = VerificationFlow(token: token)
                } catch {
                    if !Task.isCancelled, requestID == id { failedToStart = true }
                }
            }
            .onDisappear { requestID = nil }
            .alert("Could not start verification", isPresented: $failedToStart) {
                Button("OK", role: .cancel) {}
            }
            .fullScreenCover(item: $flow) { current in
                MicroblinkPlatform.view(configuration: current.configuration) { event in
                    guard flow?.id == current.id else { return }
                    switch event {
                    case .finished, .canceled:
                        flow = nil
                    case .cardScanned:
                        break
                    @unknown default:
                        break
                    }
                    onEvent(event)
                }
                .id(current.id)
                .interactiveDismissDisabled()
            }
    }
}
```

Create a new flow only when a new transaction arrives. Never replace the token in an active view. If the next destination is another modal, present it after the cover's `onDismiss`. See the [SwiftUI sample](https://github.com/microblink/microblink-platform-ios/blob/v2.0.1/Samples/MicroblinkPlatformSampleSwiftUI/MicroblinkPlatformSampleSwiftUI/ContentView.swift) for coordinating starts and events.

## Implement the app's event handler

| Event | App behavior |
| --- | --- |
| `.finished(let result)` | After the user confirms or closes Result, switch on `result.outcome`. Route `.verification(let transactionId, let state)` by verdict or handle `.canceled(let outcome)` using its ID and reason. `result.transactionId` is optional. |
| `.canceled(let state)` | Handle `state.transactionId` if present and `state.reason`. Distinguish `.userCanceled` from `.unsupportedWorkflowVersion`. For the latter, update the configured workflow before requesting another token. |
| `.cardScanned(let card)` | Forward only if needed. Keep the flow open. A scanner dismissal or correction can also return to the SDK overview without ending the session. |

Give unknown SDK enum cases a safe fallback. Use one owner for dismissal and avoid triggering business actions again from `onDisappear`.

## If the surrounding app uses UIKit

Keep the verification experience in SwiftUI. If the existing controller already obtains the token, create the same `MicroblinkPlatform.view(configuration:onEvent:)` on the main actor and present it in a full-screen `UIHostingController(rootView:)`. Use a weak reference to the active controller to ignore stale callbacks. Dismiss that controller once on a terminal event, then continue app navigation. Avoid wrapping the SDK in `UIViewControllerRepresentable`.

## Branding and checks

If requested, configure `MicroblinkPlatformTheme.shared` on the main actor before creating the view. Use SwiftUI `Color`, `Font` and `Image`. Use `localizationBundle`, `localizationTableName` and existing [mb-mp- keys](https://github.com/microblink/microblink-platform-ios/blob/v2.0.1/Localization/Localizable.xcstrings). Scanner styling is separate from `primaryColor`. Set `documentScannerAppearance`, `cardScannerAppearance` and `faceCaptureAppearance` on the theme. An explicit scanner appearance in `EngineConfiguration` replaces that whole theme default.

Check that a card event leaves the flow visible, that one terminal event closes only its own presentation, and that stale callbacks cannot close a new transaction. Test camera denial, scanner dismissal, result confirmation and return to the original app screen.
