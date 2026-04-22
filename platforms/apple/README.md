# Apple Platform Extension

Platform-specific workflows for iOS, macOS, watchOS, tvOS, and visionOS development.

## What's Included

### Architecture Rules (Swift/SwiftUI)
- **View Layer:** SwiftUI Views — pure rendering, no business logic
- **ViewModel Layer:** `@Observable` / `ObservableObject` — state management, input validation
- **Service Layer:** business logic, API coordination, data transformation
- **Model Layer:** data structures, codable conformance
- **Dependency direction:** View → ViewModel → Service → Model (never reversed)

### Security Audit Additions
- Keychain storage verification (no UserDefaults for secrets)
- App Transport Security (ATS) compliance
- Entitlements review
- Privacy manifest compliance (PrivacyInfo.xcprivacy)

### Swift-Specific Checks
- `@MainActor` usage for UI-bound code
- Proper async/await and structured concurrency
- Memory management (retain cycles, weak references)
- Protocol-oriented design patterns

### Testing Integration
- XCTest / XCUITest patterns
- Simulator vs device testing considerations
- Widget testing approach
- App Intents verification

## Usage

Copy this directory to your project or reference individual files:

```bash
cp -r platforms/apple/ your-project/.proof-first/apple/
```

These extend the core workflows — they don't replace them.
