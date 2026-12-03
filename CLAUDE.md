# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Boop is an offline social iOS app that uses Bluetooth Low Energy (BLE) and Ultra-Wideband (UWB) technology for peer-to-peer proximity-based social interactions. Users can "boop" nearby friends within touching distance, creating a chronological timeline of real-world interactions.

**Key Technologies:**
- **BLE:** Device discovery and messaging (simultaneous peripheral + central mode)
- **UWB:** Precise distance measurement (±5cm accuracy) via Nearby Interaction framework
- **CoreLocation:** Continuous location tracking with path recording during BLE sessions
- **SwiftData:** Local persistence for contacts, interaction history, and user profiles
- **Swift 6:** Latest language features with strict concurrency checking

## Build & Run

### Building from Command Line

**Important:** The Xcode project is located in the parent directory (`boop-ios.xcodeproj`), not in the source folder. All `xcodebuild` commands must run from the directory containing the `.xcodeproj`.

**Recommended build command (simulator, avoids code signing):**

```bash
# From the project root (parent of boop-ios/ source dir):
# 1. Find an available simulator UUID
xcrun simctl list devices available | grep iPhone

# 2. Build using the simulator UUID (replace with actual UUID from step 1)
xcodebuild -scheme boop-ios \
  -destination 'platform=iOS Simulator,id=<SIMULATOR-UUID>' \
  -configuration Debug build
```

**Why use a simulator UUID?** Destination by name (e.g. `name=iPhone 15`) fails if that exact simulator isn't installed. UUIDs from `xcrun simctl list` always work. Code signing is also skipped for simulator builds, avoiding provisioning profile errors.

```bash
# Other useful commands (all from project root):

# Build for device (requires code signing)
xcodebuild -scheme boop-ios -destination 'generic/platform=iOS' build

# Clean build folder
xcodebuild -scheme boop-ios clean

# Build and run tests
xcrun simctl list devices available | grep iPhone  # find a UUID first
xcodebuild -scheme boop-ios \
  -destination 'platform=iOS Simulator,id=<SIMULATOR-UUID>' \
  test
```

**Common Build Issues:**
- **"Unable to find a device matching the provided destination specifier":** The simulator name doesn't match any installed simulator. Use `xcrun simctl list devices available` to find exact names or UUIDs, and prefer UUIDs.
- **Code signing / provisioning profile errors:** These only affect device builds, not simulator builds. For device builds, ensure Team ID (P3PR8G7GB9) is configured and use `-allowProvisioningUpdates`. Note: `-allowProvisioningUpdates` still requires a valid Apple Developer account configured in Xcode.
- **"No such project" error:** Make sure you're in the directory containing `boop-ios.xcodeproj`, not in the `boop-ios/` source folder.

### Running from Xcode

1. Open `boop-ios.xcodeproj` in Xcode (not the source folder)
2. Select a target device:
   - **Simulator:** For UI development (BLE/UWB features limited)
   - **Physical Device:** Required for full BLE advertising and UWB ranging
3. Ensure automatic code signing is enabled (Team: P3PR8G7GB9)
4. Press Cmd+R to build and run

**Testing Boop Functionality:**
- Requires **two physical devices** with UWB support (iPhone 11+)
- Both devices must have the app installed and open
- Open `BoopRangingView` on both devices to initiate discovery

## Architecture rules

- SwiftData is the persistence layer. All `@Model` stored properties must be `var`.
- Views and managers never use `modelContext` or `FetchDescriptor`; go through the repository singletons (`@Query` is fine for reads).
- Never hardcode visual values; use the tokens in `DesignSystem/`. Colors are asset catalog color sets; don't redefine them on `Color`.
- Swift 6 strict concurrency: UI classes are `@MainActor`.

## Read when relevant

- `docs/architecture.md`: directory layout, persistence, Bluetooth/UWB, location, navigation, design tokens
- `docs/swift-and-design.md`: concurrency patterns, component patterns, common tasks
- `docs/date-formatting.md`: timeline headers and relative dates
- `docs/debugging.md`: build and runtime problems
- Git steps are in the `git-workflow` skill.

## Permissions

Declared in `Info.plist`:
- `NSBluetoothAlwaysUsageDescription`: Required for BLE advertising and scanning
- `NSBluetoothPeripheralUsageDescription`: Required for acting as BLE peripheral
- `NSLocationWhenInUseUsageDescription`: Required for path recording during interactions
- UWB permissions are automatically handled by Nearby Interaction framework
- Notification permissions are requested at app startup via `NotificationManager`

## Project Configuration

- **Deployment Target**: iOS 18.2
- **Swift Version**: Swift 6.0 (language mode)
- **Devices**: iPhone and iPad (universal)
- **Bundle ID**: `com.boop.boop-ios.aparna`
- **Team ID**: P3PR8G7GB9
- **Code Signing**: Automatic (requires Xcode configuration)

## Bug Tracking (Notion)

The project's bug tracker is a Notion database.

- **Database ID:** `31855bc6-997b-80f7-a3b5-d29f798adc90`
- **Data Source ID:** `31855bc6-997b-8143-978c-000ba690e1ae`

### Fetching a Bug by ID

Bugs use an auto-increment ID with the prefix `BUG-` (e.g., `BUG-1`, `BUG-12`). To look up a bug, search the database's data source using the numeric part of the ID:

```
Tool: mcp__notion__notion-search
query: "<bug title or keyword>"
data_source_url: "collection://31855bc6-997b-8143-978c-000ba690e1ae"
```

To fetch a specific bug by its `BUG-N` ID, first fetch the database, then find the entry whose `userDefined:ID` field matches the number N. You can also search by bug title keywords to find the relevant entry, then use `mcp__notion__notion-fetch` with the bug's page URL to get full details.
