# Custom SwiftUI screens with MicroblinkPlatformEngine

Build the app's overview, input, permission, error, progress and result screens in SwiftUI. Import `MicroblinkPlatformEngine` without the default UI module. The engine presents vendor scanners through a SwiftUI view modifier. If the app uses UIKit navigation, host this same SwiftUI root in a full-screen `UIHostingController`.

## Own one session per transaction

Adapt this host model to the app. It guards startup and cancellation across suspension points. The app supplies the screens and chooses when each action is available. The [custom sample](https://github.com/microblink/microblink-platform-ios/tree/v2.0.1/Samples/MicroblinkPlatformSampleCustomUI/MicroblinkPlatformSampleCustomUI) shows a complete renderer, drafts and pickers. Its `StudioEvent` is sample code.

```swift
import Combine
import MicroblinkPlatformEngine
import SwiftUI

@MainActor
final class VerificationModel: ObservableObject {
    @Published private(set) var result: StepResult?
    @Published private(set) var startError: SessionStartError?
    @Published private(set) var presentation = ScannerPresentation()
    @Published private(set) var isAdvancing = false
    @Published private(set) var status: EngineStatus = .idle

    private var session: (any Session)?
    private var observation: Task<Void, Never>?
    private var started = false
    private var closed = false
    private let onCard: (CardScanResult) -> Void

    init(onCard: @escaping (CardScanResult) -> Void) {
        self.onCard = onCard
    }

    deinit { observation?.cancel() }

    func start(
        _ configuration: EngineConfiguration,
        startSession: @MainActor (EngineConfiguration) async -> Result<SessionStart, SessionStartError>
            = MicroblinkPlatformEngine.startSession
    ) async {
        guard !started, !closed else { return }
        started = true
        switch await startSession(configuration) {
        case .failure(let error):
            if !closed { startError = error }
        case .success(let start):
            guard !closed else {
                _ = await start.session.cancel(.userCanceled)
                return
            }
            session = start.session
            presentation = start.session.scannerPresentation
            let updates = start.session.statusUpdates()
            observation = Task { [weak self] in
                for await update in updates {
                    guard !Task.isCancelled else { return }
                    self?.status = update
                }
            }
            apply(start.first)
        }
    }

    func advance(_ input: StepInput) async {
        guard let session, !isAdvancing, !closed else { return }
        if case .finished = result { return }
        isAdvancing = true
        defer { isAdvancing = false }
        let next = await session.next(input)
        if !closed { apply(next) }
    }

    private func apply(_ next: StepResult) {
        result = next
        switch next {
        case .ready(_, _, _, let output):
            if case .cardScan(_, let card) = output { onCard(card) }
        case .finished(_, _, let outcome, let output):
            observation?.cancel()
            status = .terminal(outcome)
            if case .cardScan(_, let card) = output { onCard(card) }
        default:
            break
        }
    }

    func close() async -> SessionOutcome? {
        guard !closed else { return nil }
        closed = true
        observation?.cancel()
        if case .finished(_, _, let outcome, _) = result { return outcome }
        guard let session else { return nil }
        return .canceled(await session.cancel(.userCanceled))
    }
}
```

Keep the model in a `@StateObject` for the whole transaction. Present a fresh root for each token, for example with `.fullScreenCover(item:)` and a unique flow ID. Keep the scanner modifier on a stable view **outside** the changing screens, before enabling any scanner action. Supply the screen switch in the `content` closure.

```swift
@MainActor
struct VerificationRoot<Content: View>: View {
    let configuration: EngineConfiguration
    @StateObject private var model: VerificationModel
    private let content: (VerificationModel) -> Content

    init(
        configuration: EngineConfiguration,
        onCard: @escaping (CardScanResult) -> Void,
        @ViewBuilder content: @escaping (VerificationModel) -> Content
    ) {
        self.configuration = configuration
        _model = StateObject(wrappedValue: VerificationModel(onCard: onCard))
        self.content = content
    }

    var body: some View {
        ZStack { content(model) }
            .scannerPresentation(model.presentation)
            .task { await model.start(configuration) }
            .interactiveDismissDisabled()
    }
}
```

Route every exit through one guarded host action. Await `model.close()`, deliver its outcome if present and dismiss once. A close before session creation can have no transaction ID. Preserve any startup failure reason. Canceling a task or dropping the model alone does not cancel the transaction. Avoid canceling on every disappearance because the scanner can cover the host.

## Drive the screens

Render `startError` or `result`, showing startup progress until one arrives. `.invalidSDKConfiguration` needs a valid backend token. `.unsupportedWorkflowVersion(workflowVersion:sdkVersion:)` requires a compatible workflow and a fresh transaction. Neither returns a session.

Startup already queried the workflow. Render `start.first` even if it is `.failed`. Use the same handling for later results. Use `status` only for activity such as `.uploadingFile(percentComplete:)`. Disable advancing while busy, keep Close available, and never loop over `next`.

| Result or action | Render and handle |
| --- | --- |
| `.ready(_, let workflow, let action, _)` | Update the overview from `workflow.steps`, `currentStepId` and `completedStepIds`. Route by `action`. |
| `.engineStep(let step, let type)` | On Continue call `await model.advance(.none)` once. The engine presents the scanner. |
| `.inputStep(let step, let request)` | Open the matching form or upload locally. Only advance on submission with the typed input below. |
| `.blocked(_, _, let blocker)` | Handle `.permissionRequired(.camera(let shouldShowRationale), _, _)`. Engine requests undetermined access. Offer Settings when needed and retry with `.none` after access changes. |
| `.failed(_, _, let error, let recoverable, let retryAction)` | Apply the retry rules below. Treat unsupported cases as errors with an exit. |
| `.finished(_, _, let outcome, _)` | Show the actual outcome. Confirm or close to deliver it once. Stop advancing. |

Consume `lastStepOutput` when applying **both** ready and finished results, as above. SwiftUI redraws and value-based change observers are unreliable ways to count distinct card events.

## Collect typed input

Keep the draft with the step ID and an equal `InputRequest`. Replace it on a new step or changed request, and ignore late picker callbacks from older drafts. Keep the draft available until the engine resolves the submission.

- **Form** — Render `.form(fields:isKioskModeEnabled:)` using `FormField.kind`, `isRequired`, labels and defaults. Submit all `[FormFieldValue]` in `.formSubmission(values)`. Use the exact `field.name` for `fieldName:`. Respect optional empty values.
- **ID** — For `.uploadIdDocument`, collect JPEG/PNG front and, if `isOnlyFrontSide == false`, back. Submit `.uploadIdDocument(front: front, back: back)`.
- **Other document** — For `.uploadNonIdDocument`, select from `allowedDocuments` and honor the selected document's `allowedFileTypes`. Submit `.uploadNonIdDocument(documentType: selected.documentType, file: file)`. Preserve unknown strings and supply the selected type even for one choice. With no choices, use `nil` for the type. An empty MIME list allows JPEG, PNG and PDF.

| Form kind | Value to submit |
| --- | --- |
| `.text` | `.text(fieldName:value:)` for the requested subtype |
| `.number(.integer)`, `.number(.decimal)` | `.integer` with `Int64`, `.decimal` with `Decimal`. Reject invalid or overflowing numbers. |
| `.bool` | `.bool` with `Bool?`. Distinguish unanswered `nil` from `false`. |
| `.dateTime(.date)`, `.dateTime(.time)`, `.dateTime(.dateTime)` | `.date`, `.time`, `.dateTime` formatted as `yyyy-MM-dd`, `HH:mm:ss`, `yyyy-MM-dd'T'HH:mm:ss` in the current time zone. Accept defaults with minute precision too. |
| `.file(.image)`, `.file(.pdf)` | `.file` with a JPEG/PNG or PDF `UploadFile` respectively. |

Use `UploadFile(contentType:fileName:source:)` with accurate MIME type and `.data(Data)` or `.file(URL)`. Keep security-scoped files readable through submission and retries. Preflight with `UploadValidation.rejection(byteCount:header:allowedContentTypes:)` using the real size and at least the first four bytes. `UploadValidation.maximumByteCount` is 20 MiB per file including form attachments. `recommendedMaxFileSizeKb` is a hint. Engine validates again.

## Recover and test

- Require `recoverable == true` **and** a recognized retry action. Otherwise offer Close.
- For `.callNextWithoutInput`, Retry advances with `.none`. The engine can poll an uncertain delivery. Do not reopen or resend potentially accepted input. When the failed call was Continue on an `.engineStep`, including the user closing the scanner (`.stepValidation(.stepCanceled, _)`), return to the overview like the default UI. Its Continue advances with `.none` and presents the scanner again.
- For `.resubmitHostInput(let kind)`, restore the matching draft for correction. Show `.invalidFormInput` by field and `.invalidUploadInput` by picker. Retain drafts and files on transport failure. On a service upload rejection, clear rejected files and keep document selection.

In tests, inject a `startSession` closure returning `.success(SessionStart(session: fake, first: first))` with a scripted `Session`. Include a failed first result, opening input with zero advances, double Continue, both retry actions, permission return, repicking a rejected upload, card output on the final step and closure during startup or an in-flight call.
