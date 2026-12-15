<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/blinkid/blinkid-ios/Images/logo-microblink.png" alt="Microblink Logo" title="Microblink Logo">
</p>

[![Platform iOS](https://img.shields.io/badge/Platform-iOS-blue)](https://img.shields.io/badge/Platform-iOS-blue)
[![Swift Package Manager Compatible](https://img.shields.io/badge/Swift_Package_Manager-compatible-orange)](https://img.shields.io/badge/Swift_Package_Manager-compatible-orange)

# MicroblinkPlatform SDK for iOS

Microblink Platform iOS SDK runs identity verification workflows with document scanning, guided face capture, payment card scanning, forms, and document uploads. V2 provides two integration options: the default SwiftUI experience in `MicroblinkPlatform`, or your own screens backed by `MicroblinkPlatformEngine`.

## Table of Contents

- [Requirements](#requirements)
- [MicroblinkPlatform Server compatibility](#microblinkplatform-server-compatibility)
- [Integrate with an AI coding agent](#integrate-with-an-ai-coding-agent)
- [SDK integration](#sdk-integration)
  - [Swift Package Manager](#swift-package-manager)
  - [Clone](#clone)
  - [SwiftUI](#swiftui)
  - [Engine only (custom UI)](#engine-only-custom-ui)
    - [Own the session](#own-the-session)
    - [Bind scanner presentation](#bind-scanner-presentation)
    - [Render results and submit input](#render-results-and-submit-input)
    - [Retry and cancellation](#retry-and-cancellation)
- [Sample apps](#sample-apps)
- [Changing default strings](#changing-default-strings)
- [Customizing the look](#customizing-the-look)

## Requirements

- iOS 17.0 or later.
- `NSCameraUsageDescription` in your app's Info.plist, explaining why the app needs camera access. Both integration options require this.

## MicroblinkPlatform Server compatibility

Your app collects consent, and your backend creates the transaction through the Microblink Platform Agent API before the SDK starts. Keep Agent credentials on your backend. Transaction creation includes the `workflowId`, `platform: "iOS"`, and consent: `userId`, affirmative processing/storage permission, the user's training preference, and `givenOn`. If the user declines consent, do not create a transaction or start the SDK.

Return the transaction's `sdkConfiguration` string to your app and pass it unchanged to `ServiceSettings`. The token supplies transaction identity, authorization, and the Edge API URL. The SDK uses that configuration to execute the existing workflow; it does not create transactions or collect consent. Create a fresh flow for each transaction token.

> [!IMPORTANT]
> You need a configured workflow and access to the Microblink Platform API. [Contact Microblink](https://microblink.com/contact-us/) to obtain access.

## Integrate with an AI coding agent

The [Microblink Platform iOS skill](skills/microblink-platform-ios/SKILL.md) helps your agent add v2 or migrate an existing v1 integration. It always recommends **SwiftUI** for both the default UI and custom workflow screens. An existing UIKit app can present the SwiftUI flow in a `UIHostingController`.

Install the skill once in **your app repository**. Adding the Swift package alone does not install the skill.

With the [Skills CLI](https://github.com/vercel-labs/skills), run this command from your app's root and select your coding agent.

```sh
npx skills add microblink/microblink-platform-ios --skill microblink-platform-ios
```

You can also copy the entire [skill folder](skills/microblink-platform-ios) from this repository's main branch into your agent's skills directory. For [Codex](https://developers.openai.com/codex/skills/), the project path is `.agents/skills/microblink-platform-ios/SKILL.md` with `references/` alongside it. For [Claude Code](https://code.claude.com/docs/en/skills), use `.claude/skills/microblink-platform-ios/SKILL.md`.

Open your app in the agent and try one of these prompts.

- “Implement MicroblinkPlatform in my iOS application.” The skill uses the default UI for a new integration.
- “Build custom SwiftUI verification screens using MicroblinkPlatformEngine.”
- “Upgrade MicroblinkPlatform from v1 to v2 using SwiftUI and preserve our navigation and result handling.”

If your app already has a consent screen and a backend method that returns `sdkConfiguration`, point the agent to them. Otherwise, see [server compatibility](#microblinkplatform-server-compatibility) for the backend work needed before a live verification. Keep credentials and real transaction tokens out of prompts.

## SDK integration

Choose the modules your app needs:

| Integration | Platform modules | Your app provides |
| --- | --- | --- |
| Default UI | `MicroblinkPlatform` and `MicroblinkPlatformEngine` | Consent, a transaction token, presentation/dismissal, and event handling |
| Engine only | `MicroblinkPlatformEngine` | The above, plus workflow, form, upload, permission, error, and result screens, and session lifecycle handling |

Both options use the engine's vendor scanner UI, including Biometrics guided face capture. Engine-only integration still needs scanner dependencies and a SwiftUI presentation host; UIKit apps can use `UIHostingController`.

### Swift Package Manager

1. In Xcode, choose **File > Add Package Dependencies**.
2. Enter [the package repository](https://github.com/microblink/microblink-platform-ios.git).
3. Select **Exact Version** and the v2 release you intend to integrate. These APIs are not available in v1 packages.
4. Add the products for your integration:

| Products | Default UI | Engine only |
| --- | --- | --- |
| `MicroblinkPlatform` | Required | Not used |
| `MicroblinkPlatformEngine` | Required | Required |
| `BlinkIDVerifyUX`, `BlinkIDVerify`, `BlinkCardUX`, `BlinkCard` | Required | Required |
| `BiometricsSDK`, `BiometricsEngine` | Required for face capture | Required for face capture |

### Clone

For manual integration, clone [this repository](https://github.com/microblink/microblink-platform-ios.git) and use the XCFrameworks in [Frameworks](Frameworks) from the matching v2 release. You can also open the included sample projects directly to use the checkout as a local Swift package.

For v2, link and embed `MicroblinkPlatformEngine.xcframework`; also link and embed `MicroblinkPlatform.xcframework` for default UI. Include the matching scanner dependencies and their resources:

- BlinkID Verify `4000.0.3`: `BlinkIDVerifyUX` and its dependencies from the [BlinkID Verify repository](https://github.com/microblink/blinkid-verify-ios).
- BlinkCard `3001.0.2`: `BlinkCardUX` and its dependencies from the [BlinkCard repository](https://github.com/microblink/blinkcard-ios).
- For face capture: `BiometricsSDK.xcframework` and `BiometricsEngine.xcframework` from the matching SDK distribution. Missing Biometrics frameworks cause face steps to fail.

Embed and sign dynamic frameworks in the host app and retain dependency resource bundles and privacy manifests. Use compatible dependency versions from the same release.

### SwiftUI

Present a new `VerificationFlow` in a `fullScreenCover` after obtaining the transaction token. The SDK starts and retains its engine session, renders workflow screens, and binds scanner presentation automatically. Create a new view identity for each transaction, as the [default sample's ContentView](Samples/MicroblinkPlatformSampleSwiftUI/MicroblinkPlatformSampleSwiftUI/ContentView.swift) does with an identifiable flow. Do not replace the token inside an already-running flow.

UIKit hosts can present the same `MicroblinkPlatform.view(configuration:onEvent:)` in a full-screen `UIHostingController` and dismiss it on terminal events. A `UIViewControllerRepresentable` wrapper is not needed for SwiftUI hosts.

```swift
import MicroblinkPlatform
import MicroblinkPlatformEngine
import SwiftUI

@MainActor
struct VerificationFlow: View {
    let sdkConfiguration: String
    let onFinished: (MicroblinkPlatformResult) -> Void
    let onCanceled: (MicroblinkPlatformCancelState) -> Void
    let onCardScanned: (CardScanResult) -> Void
    @Environment(\.dismiss) private var dismiss

    var body: some View {
        MicroblinkPlatform.view(
            configuration: EngineConfiguration(
                service: ServiceSettings(sdkConfiguration: sdkConfiguration)
            )
        ) { event in
            switch event {
            case .finished(let result):
                dismiss()
                onFinished(result)
            case .canceled(let state):
                dismiss()
                onCanceled(state)
            case .cardScanned(let card):
                onCardScanned(card)
            @unknown default:
                break
            }
        }
        .interactiveDismissDisabled()
    }
}
```

The default UI reports these events:

| Event | Host behavior |
| --- | --- |
| `.finished(MicroblinkPlatformResult)` | Dismiss and inspect `result.outcome`. `.verification(transactionId:state:)` provides `.accept`, `.reject`, or `.review`; an outcome can also be `.canceled`. The event alone does not mean acceptance. |
| `.canceled(MicroblinkPlatformCancelState)` | Dismiss and handle `state.reason` and the optional `state.transactionId`. |
| `.cardScanned(CardScanResult)` | Handle the intermediate card output and leave the flow open for subsequent steps or the final result. |

The default UI shows Home before each ready step, including forms and uploads. Start/Continue opens the input screen or runs its scanner; workflow completion opens Result. `.finished` is emitted when the user confirms or closes Result. Closing a scanner or a recoverable scanner error returns Home; closing a recoverable form/upload error restores its input draft. Terminal events are emitted once.

`CardScanResult` contains `isCardNumberValid`, optional `cardNumber`, `owner`, `expiryDate` (`MM/yyyy`), and `cvv`. Host card values are unmasked; image redaction and backend text masking do not mask these values. Separate accepted scans can return identical values, so handle each event.

### Engine only (custom UI)

Import `MicroblinkPlatformEngine` without `MicroblinkPlatform`. The [custom sample](Samples/MicroblinkPlatformSampleCustomUI) is a complete reference for host-owned workflow screens, input drafts, and scanner styling. Your app renders the workflow and collects host input; the engine handles Edge requests, validation, scanner capture, and feedback submission. Use `StepResult` for navigation and `EngineStatus` only for transient activity, including upload percentage.

#### Own the session

This adapter retains one session, handles the initial result, observes activity, forwards card output, and prevents a late startup/advance result from reopening a closed flow. It is host code to adapt, not a type supplied by the SDK.

```swift
import Combine
import MicroblinkPlatformEngine
import SwiftUI

@MainActor
final class EngineVerificationModel: ObservableObject {
    @Published private(set) var result: StepResult?
    @Published private(set) var status: EngineStatus = .idle
    @Published private(set) var startError: SessionStartError?
    @Published private(set) var isAdvancing = false
    @Published private(set) var scannerPresentation = ScannerPresentation()

    private var session: (any Session)?
    private var statusTask: Task<Void, Never>?
    private var didStart = false
    private var isClosed = false
    private let onCardScanned: (CardScanResult) -> Void

    init(onCardScanned: @escaping (CardScanResult) -> Void) {
        self.onCardScanned = onCardScanned
    }

    deinit { statusTask?.cancel() }

    func start(configuration: EngineConfiguration) async {
        guard !didStart, !isClosed else { return }
        didStart = true
        switch await MicroblinkPlatformEngine.startSession(configuration) {
        case .failure(let error):
            if !isClosed { startError = error }
        case .success(let start):
            guard !isClosed else {
                _ = await start.session.cancel(.userCanceled)
                return
            }
            session = start.session
            scannerPresentation = start.session.scannerPresentation
            status = start.session.status
            let updates = start.session.statusUpdates()
            statusTask = Task { @MainActor [weak self] in
                for await status in updates {
                    guard !Task.isCancelled else { return }
                    self?.status = status
                }
            }
            apply(start.first)
        }
    }

    func advance(_ input: StepInput) async {
        guard let session, !isAdvancing, !isClosed else { return }
        if case .finished = result { return }
        isAdvancing = true
        defer { isAdvancing = false }
        let next = await session.next(input)
        guard !isClosed else { return }
        apply(next)
    }

    // Await this before dismissing an unfinished custom flow.
    @discardableResult
    func close() async -> CanceledOutcome? {
        guard !isClosed else { return nil }
        isClosed = true
        statusTask?.cancel()
        if case .finished = result { return nil }
        return await session?.cancel(.userCanceled)
    }

    private func apply(_ next: StepResult) {
        result = next
        let output: StepOutput?
        switch next {
        case .ready(_, _, _, let lastStepOutput):
            output = lastStepOutput
        case .finished(_, _, let outcome, let lastStepOutput):
            statusTask?.cancel()
            status = .terminal(outcome)
            output = lastStepOutput
        default:
            output = nil
        }
        if case .cardScan(_, let card) = output {
            onCardScanned(card)
        }
    }
}
```

`startSession` already performs the first Edge resume. Process `SessionStart.first`; do not call `next(.none)` immediately just because startup succeeded. Invalid tokens and incompatible workflow versions return `SessionStartError` without a session. A successful `startSession` can still return `.failed` as its `first` result; inspect that result and its retry action before advancing.

#### Bind scanner presentation

Keep the model and `.scannerPresentation(_:)` on a stable root view for the entire flow. The generic container below accepts your screen renderer as `content`; implement that renderer using the result/input tables below. It does not supply forms or other Platform screens.

```swift
@MainActor
struct EngineVerificationHost<Content: View>: View {
    let configuration: EngineConfiguration
    private let content: (EngineVerificationModel) -> Content
    @StateObject private var model: EngineVerificationModel

    init(
        configuration: EngineConfiguration,
        onCardScanned: @escaping (CardScanResult) -> Void,
        @ViewBuilder content: @escaping (EngineVerificationModel) -> Content
    ) {
        self.configuration = configuration
        self.content = content
        _model = StateObject(wrappedValue: EngineVerificationModel(onCardScanned: onCardScanned))
    }

    var body: some View {
        content(model)
            .scannerPresentation(model.scannerPresentation)
            .task { await model.start(configuration: configuration) }
            .interactiveDismissDisabled()
    }
}
```

Pass `EngineConfiguration(service: ServiceSettings(sdkConfiguration: token))` to the host, optionally supplying `scannerAppearance` as shown in [Customizing the look](#customizing-the-look). Keep one host/model per transaction.

In your Close button, await `model.close()` before dismissing the custom flow and handle its optional cancellation outcome. Closing during startup is also handled: a session that arrives later is canceled. For a finished result, deliver `SessionOutcome` and dismiss when your result UI is acknowledged. Route every exit through this lifecycle; simply releasing the model or cancelling the task awaiting `next` does not cancel the backend session. Do not cancel on every `onDisappear`, because presenting a scanner can temporarily cover the host view. Disable submission/continue actions while `isAdvancing` is true, but keep an explicit cancellation action available.

#### Render results and submit input

While `result` and `startError` are both `nil`, show your startup UI. If `startError` is set, show an initialization failure. Once a result arrives:

| `StepResult` | Custom UI behavior | Next action |
| --- | --- | --- |
| `.ready` with `.engineStep(step:type:)` | Show the workflow overview and the pending scanner step | On Continue, `await model.advance(.none)`; Engine presents the scanner |
| `.ready` with `.inputStep(step:request:)` | Show the overview, then your form/upload view using `InputRequest` | Open input locally; submit its matching `StepInput` when the user is ready |
| `.blocked` with `.permissionRequired` | Show camera permission guidance and a Settings action when needed | After permission changes, `await model.advance(.none)` |
| `.failed` | Show validation, transport, or workflow feedback | Follow `recoverable` and `retryAction` as described below |
| `.finished` | Show/deliver the actual `SessionOutcome` (`accept`, `reject`, `review`, or cancellation) | Acknowledge and dismiss; do not call `next` again |

Use `workflow.steps`, `workflow.currentStepId`, and `workflow.completedStepIds` to update your overview after each ready result. Go directly to your result screen on `.finished`. Engine does not render HomeScreen or ResultScreen for custom hosts. Consume `lastStepOutput` from both `.ready` and `.finished`; the adapter forwards `.cardScan` once per returned result, without deduplicating separate scans with identical card values.

| `InputRequest` | Build this UI | Submit through `model.advance` |
| --- | --- | --- |
| `.form(fields:isKioskModeEnabled:)` | Controls matching each field's `kind`, name, required flag, and default value | `.formSubmission([FormFieldValue])` |
| `.uploadIdDocument(...)` | Front-side picker and a back-side picker when `isOnlyFrontSide` is false | `.uploadIdDocument(front: UploadFile, back: UploadFile?)` |
| `.uploadNonIdDocument(...)` | Allowed-document selector and a picker honoring its `allowedFileTypes` | `.uploadNonIdDocument(documentType: selectedDocument.documentType, file: UploadFile)` |

For example, these host helpers submit a text field from the returned form request and ID images already encoded as JPEG:

```swift
extension EngineVerificationModel {
    func submitTextField(named fieldName: String, value: String?) async {
        // For a multi-field form, collect and submit all field values together.
        await advance(.formSubmission([.text(fieldName: fieldName, value: value)]))
    }

    func submitIDImages(frontJPEG: Data, backJPEG: Data?) async {
        let front = UploadFile(contentType: "image/jpeg", fileName: "front.jpg", source: .data(frontJPEG))
        let back = backJPEG.map {
            UploadFile(contentType: "image/jpeg", fileName: "back.jpg", source: .data($0))
        }
        await advance(.uploadIdDocument(front: front, back: back))
    }

    func submitDocument(_ document: AllowedDocument, file: UploadFile) async {
        await advance(.uploadNonIdDocument(documentType: document.documentType, file: file))
    }
}
```

Forms also support `.integer`, `.decimal`, `.bool`, `.date`, `.time`, `.dateTime`, and `.file` values. Match the field names/types in the request. Preserve unanswered Boolean fields as `nil`, distinct from `false`; retain drafts per step and request. Preserve defaults and optional empty values, and reject invalid or overflowing numbers. For dates/times, the default UI submits `yyyy-MM-dd`, `HH:mm:ss`, and `yyyy-MM-dd'T'HH:mm:ss` in the current time zone. Form attachments accept PDF for PDF fields and JPEG/PNG for image fields, with a 20 MiB per-file limit.

`UploadFile` accepts `.data(Data)` or `.file(URL)` sources. Keep file URLs readable, including any security-scoped access, until submission completes. Encode camera/library images as JPEG or PNG; ID uploads accept those image types, and non-ID uploads may also accept PDF when the selected document permits it. Use `UploadValidation.rejection(...)` for picker preflight; it checks against `UploadValidation.maximumByteCount`, the service's 20 MiB per-file limit. A step's `recommendedMaxFileSizeKb` is an informational hint that neither the service nor Engine enforces. Engine validates submissions again.

#### Retry and cancellation

- With `recoverable == true` and `.callNextWithoutInput`, offer Retry and call `await model.advance(.none)`. Engine decides whether to capture again, resend an unsent capture, or poll an uncertain submission. Do not resubmit form/upload data during polling.
- With `recoverable == true` and `.resubmitHostInput`, reopen the matching input draft, allow correction, and submit its typed input again. Display `.invalidFormInput` by field and `.invalidUploadInput` with the selected upload. Keep drafts/files after network failures; a backend upload rejection should clear the rejected files and request new ones.
- A canceled scanner can return a recoverable `.stepValidation(reason: .stepCanceled, ...)`; return to the overview and let the user continue again. This is different from cancelling the entire session.
- If a failure is nonrecoverable or has no retry action, present the failure and offer Close. Await `model.close()` when abandoning the session. Never infer an accepted/rejected verification verdict from an error or HTTP status.

The engine requests camera permission when it is undetermined. For denied/restricted access, offer Settings and retry after access changes. Only one `next` operation may run at a time; concurrent calls fail instead of queuing. Cancel status observation when your host is done. Explicit session cancellation releases capture and finishes status streams without waiting for the network; repeated cancellation returns the cached outcome.

## Sample apps

Both samples use the local Swift package at the root of this checkout:

| Sample | Integration |
| --- | --- |
| [MicroblinkPlatformSampleSwiftUI](Samples/MicroblinkPlatformSampleSwiftUI) | Default UI through `MicroblinkPlatform`, backed by `MicroblinkPlatformEngine` |
| [MicroblinkPlatformSampleCustomUI](Samples/MicroblinkPlatformSampleCustomUI) | Custom workflow screens using only `MicroblinkPlatformEngine` |

Open the matching `.xcodeproj` inside each sample folder and select its app scheme. Both projects use the local package. They currently share a bundle identifier; assign different bundle IDs in Xcode if you want to install both apps on the same device.

To start a transaction:

1. Paste an existing `sdkConfiguration`, or enter an Agent API base URL ending in `/agent/api/v2`, client ID, client secret, workflow ID, and user ID. The sample appends `/transaction` when creating a transaction; user ID starts as an editable UUID.
2. For creation in the sample, set **Allow processing and storage (required)** and **Allow training (optional)** to reflect the user's consent, then choose **Create transaction**. The client validates required consent before sending the request and includes `platform: "iOS"` and a current `givenOn` timestamp. The returned token populates the token field, and the consent toggles reset. Pasted tokens must already represent transactions created with consent.
3. Choose **Start verification**. Both samples disable startup during transaction creation, create a fresh flow per token, handle completion/cancellation, and count intermediate card events without retaining card data. Tokens and credentials are kept in memory only.

> [!IMPORTANT]
> `AgentTokenClient` and `AgentTransactionForm` are sample code, not SDK APIs. The default sample's [ContentView](Samples/MicroblinkPlatformSampleSwiftUI/MicroblinkPlatformSampleSwiftUI/ContentView.swift) presents `MicroblinkPlatform.view`. The custom sample's [ContentView](Samples/MicroblinkPlatformSampleCustomUI/MicroblinkPlatformSampleCustomUI/ContentView.swift) presents its own [CustomFlowView](Samples/MicroblinkPlatformSampleCustomUI/MicroblinkPlatformSampleCustomUI/Flow/CustomFlowView.swift), backed by [CustomFlowModel](Samples/MicroblinkPlatformSampleCustomUI/MicroblinkPlatformSampleCustomUI/Flow/CustomFlowModel.swift). Its `StudioEvent` type is a sample host callback, not `MicroblinkPlatformEvent` or an engine API.

The samples require iOS 17 or later and include scanner dependencies. For device testing, configure your signing team and use a workflow with valid scanner licenses. Production apps obtain tokens from their backend; transaction creation and consent remain host responsibilities.

## Changing default strings

Use the `mb-mp-` keys from the [Localizable.xcstrings catalog](Localization/Localizable.xcstrings) to override default UI text in your app. You can override only the keys you need; missing host keys fall back to the framework catalog, then to the English fallback.

Configure the theme on the main actor before creating the SDK view:

```swift
import MicroblinkPlatform
import SwiftUI

@MainActor
func configurePlatformStrings() {
    MicroblinkPlatformTheme.shared.localizationBundle = .main
    // Optional; omit when using the standard Localizable table.
    MicroblinkPlatformTheme.shared.localizationTableName = "VerificationStrings"
}
```

Scanner localization is separate. `ScannerAppearance.localizationTableName` is forwarded to the scanner SDKs. BlinkCard supports `CardScanAppearance.localizationBundle`, `localizationTableName`, and `language`; its table override takes precedence over the shared table. The current document and face integrations do not expose a host localization bundle, so a shared table name alone does not activate host translations for those scanners. Engine-only hosts localize their own workflow screens. The custom sample demonstrates card scanner overrides in [StudioCardScanner.xcstrings](Samples/MicroblinkPlatformSampleCustomUI/MicroblinkPlatformSampleCustomUI/Resources/StudioCardScanner.xcstrings).

## Customizing the look

The default UI supports colors, fonts, images, and corner radii through `MicroblinkPlatformTheme.shared`. To rearrange screens or add/remove UI elements, use the engine-only integration and build your own workflow screens.

Configure the theme on the main actor before constructing the SDK view. V2 uses SwiftUI `Color`, `Image`, and `Font` values:

```swift
import MicroblinkPlatform
import MicroblinkPlatformEngine
import SwiftUI

@MainActor
func configurePlatformAppearance() {
    let theme = MicroblinkPlatformTheme.shared
    theme.primaryColor = .purple
    theme.mainScreenMainImage = Image(systemName: "person.text.rectangle")
    theme.mainScreenTitleFont = .title.bold()
    theme.buttonCornerRadius = 12

    theme.documentScannerAppearance.documentScanAlertButtonColor = .purple
    theme.cardScannerAppearance.alertButtonColor = .purple
    theme.faceCaptureAppearance.onboarding.button.color = .purple
}
```

`primaryColor` styles Platform screens; scanner colors are configured separately. `DocumentScanAppearance` is shared by BlinkID and document verification, `CardScanAppearance` styles BlinkCard, and `FaceCaptureAppearance` styles Biometrics guided capture. Both face instruction kinds use the Biometrics UI.

For engine-only integration, pass scanner styling directly in `EngineConfiguration`. The same configuration also works with the default UI:

```swift
import MicroblinkPlatformEngine
import SwiftUI

@MainActor
func makeConfiguration(token: String) -> EngineConfiguration {
    var document = DocumentScanAppearance()
    document.documentScanAlertButtonColor = .purple

    var card = CardScanAppearance()
    card.alertButtonColor = .purple

    var face = FaceCaptureAppearance()
    face.onboarding.button.color = .purple

    return EngineConfiguration(
        service: ServiceSettings(sdkConfiguration: token),
        scannerAppearance: ScannerAppearance(
            documentScannerAppearance: document,
            cardScannerAppearance: card,
            faceCaptureAppearance: face
        )
    )
}
```

The default UI fills each whole scanner appearance from `MicroblinkPlatformTheme.shared` only when that configuration value is `nil`. An explicit appearance replaces that whole fallback; its individual fields are not merged with the Platform theme. Nil document/card properties preserve the vendor's current values, including previous overrides, while face appearance starts from fresh defaults per capture. The default UI requests light appearance; engine-only hosts choose their own color scheme.

The custom sample's [StudioScannerAppearance](Samples/MicroblinkPlatformSampleCustomUI/MicroblinkPlatformSampleCustomUI/Chrome/StudioScannerAppearance.swift) demonstrates document, card, and face styling without importing the default UI module. Its launch screen passes the same appearance configuration for pasted tokens and transactions created through the sample form.

<p align="center"><img src="Customizations/customization-1.jpg" alt="Customization 1" title="Customization 1"></p>
<p align="center"><img src="Customizations/customization-2.jpg" alt="Customization 2" title="Customization 2"></p>
<p align="center"><img src="Customizations/customization-3.jpg" alt="Customization 3" title="Customization 3"></p>
<p align="center"><img src="Customizations/customization-4.jpg" alt="Customization 4" title="Customization 4"></p>
<p align="center"><img src="Customizations/customization-5.jpg" alt="Customization 5" title="Customization 5"></p>
