# Architecture

### Directory Structure

Top-level workspace:
```
boop-ios.xcodeproj/            # Xcode project (open this, not the source folder)
boop-ios/                      # Main app source root (see below)
BoopLiveActivity/              # Live Activity widget extension
│   ├── BoopLiveActivityLiveActivity.swift
│   ├── BoopLiveActivityBundle.swift
│   └── Info.plist
Shared/                        # Code shared between app and widget targets
│   └── BoopLiveActivityAttributes.swift
design-tokens/                 # Figma design token JSON source files
```

Main app source (`boop-ios/`):
```
boop-ios/                              # Source root
├── boop_iosApp.swift                  # App entry point, ModelContainer setup
├── BoopManager.swift                  # Orchestration layer (boop + persistence + location)
├── LocationManager.swift              # CoreLocation tracking with path buffer
├── StorageCoordinator.swift           # Async storage init
├── Views/
│   ├── RootView.swift                 # Root navigation wrapper
│   ├── MainTabView.swift              # 4-tab navigation
│   ├── BoopTimelineView.swift         # Timeline feed
│   ├── BoopRangingView.swift          # Proximity-based auto-boop UI
│   ├── BoopInteractionListView.swift  # Demo/preview list view
│   ├── ContactsView.swift             # Contacts list
│   ├── ContactDetailView.swift        # Contact detail (navigation push)
│   ├── ProfileView.swift              # Profile display/edit (uses ModelContext)
│   ├── ProfileSetupView.swift         # Onboarding flow (with PhotosPicker)
│   ├── AddManualBoopView.swift        # Manual boop entry sheet
│   └── LiveActivityManager.swift      # Live Activity management
├── Bluetooth/
│   ├── BluetoothManager.swift         # BLE coordinator
│   ├── BluetoothManagerService.swift  # Central + Peripheral implementation
│   ├── UWBManager.swift               # UWB ranging (per-device NISession)
│   └── UWBService.swift               # Distance threshold logic
├── Model/
│   ├── PersistentModel/               # SwiftData @Model classes
│   │   ├── Contact.swift              # @Model — contact profiles
│   │   ├── UserProfile.swift          # @Model — user's own profile
│   │   ├── BoopInteraction.swift      # @Model — interactions with path data
│   │   └── NotificationIntent.swift   # @Model — scheduled notifications
│   ├── ModelRepository/               # Singleton data access layer
│   │   ├── ModelContextProvider.swift # Shared ModelContext owner
│   │   ├── ContactRepository.swift    # Contact CRUD
│   │   ├── BoopInteractionRepository.swift  # Interaction CRUD + session enrichment
│   │   └── UserProfileRepository.swift      # Profile CRUD
│   ├── Boop.swift                     # Value types: Boop struct + BoopEvent
│   ├── BluetoothMessage.swift         # Binary BLE protocol
│   ├── NearbyDevice.swift
│   ├── ConnectionRequest.swift
│   └── ConnectionResponse.swift
├── DataStore/
│   ├── UserDataStore.swift            # UserDefaults actor (local device UUID storage)
│   └── UserDefaults/
│       ├── UserDefaultsKeys.swift
│       └── UserDefaultsUtility.swift
├── Notifications/
│   ├── NotificationManager.swift      # Authorization handling
│   ├── NotificationScheduler.swift    # Schedule creation/sync
│   ├── NotificationBuilder.swift      # Content construction
│   ├── NotificationTrigger.swift      # Trigger type definitions
│   └── NotificationType.swift         # Notification type enum
├── Components/
│   ├── BoopInteractionCard.swift      # Timeline card (with map support)
│   ├── BoopInteractionTimelineBody.swift  # Reusable timeline body + detail view with map
│   ├── ContactInteractionCard.swift   # Contact list card
│   ├── ProfileDisplayCard.swift       # Profile card with avatar display
│   └── Gradient/
│       ├── AnimatedMeshGradient.swift  # 3x3 MeshGradient animation
│       ├── StyledTextField.swift
│       ├── DatePickerField.swift
│       └── DisplayColorPickerSheet.swift
├── DesignSystem/
│   ├── Colors+DesignSystem.swift
│   ├── Typography+DesignSystem.swift
│   ├── Spacing+DesignSystem.swift
│   ├── Sizes+DesignSystem.swift       # Includes MapSize tokens
│   ├── Radius+DesignSystem.swift
│   └── ViewModifiers+DesignSystem.swift
├── Utilities/
│   └── StringSanitization.swift
└── Widgets/                           # Reserved, currently empty
```

### Persisted Data Store

The app uses **SwiftData as its primary persistence layer** for all user data (profiles, contacts, interactions, notifications). `UserDataStore` / UserDefaults is only used to persist the local device UUID for BLE identity.

#### SwiftData Models

**`Contact`** (`Model/PersistentModel/Contact.swift`)
- `uuid: UUID` — remote device's UUID
- `displayName: String`, `birthday: Date?`, `bio: String?`
- `gradientColorsData: [String]` — colors stored as strings, converted via `colorToString()`/`stringToColor()`
- `@Relationship(deleteRule: .cascade, inverse: \BoopInteraction.contact) var interactions: [BoopInteraction]` — one-to-many, cascade delete

**`BoopInteraction`** (`Model/PersistentModel/BoopInteraction.swift`)
- `id: UUID`, `title: String`, `location: String` (reverse-geocoded), `timestamp: Date`
- `endTimestamp: Date?` — end of the BLE session (defaults to +2 hours for manual boops)
- `imageData: [Data]` — photo attachments
- `pathCoordinatesData: Data?` — JSON-encoded `[PathCoordinate]` for the path traveled during the interaction
- `pathCoordinates: [CLLocationCoordinate2D]` — computed property that encodes/decodes the path data
- `contact: Contact?` — inverse relationship back to Contact

**`UserProfile`** (`Model/PersistentModel/UserProfile.swift`)
- `name: String`, `createdAt: Date`, `avatarData: Data?`, `birthday: Date?`, `bio: String?`
- `gradientColorsData: [String]` — same color storage pattern as Contact

**`NotificationIntent`** (`Model/PersistentModel/NotificationIntent.swift`)
- `id: UUID`, `typeIdentifier: NotificationTypeIdentifier`, `entityUUID: UUID?`
- `title: String`, `body: String`, `isActive: Bool`
- Trigger config: `triggerKind`, `triggerInterval`, `triggerWeekday`, `triggerHour`, `triggerMinute`
- Types: `.contactReminder`, `.weeklyPlanning`

**Critical rule:** All `@Model` stored properties must be `var` (not `let`) for Swift 6 compatibility.

#### ModelContainer Setup (`boop_iosApp.swift`)

```
Schema: [Contact, UserProfile, BoopInteraction, NotificationIntent]
```

The app entry point creates the `ModelContainer` asynchronously after `StorageCoordinator` finishes directory setup. A loading screen shows until the container is ready, then `RootView` receives it via `.modelContainer()`. After the container is created, the three repository singletons are initialized with it.

#### Model Repositories (`Model/ModelRepository/`)

`@MainActor` singleton classes that encapsulate all imperative SwiftData access. All repositories share a single `ModelContext` owned by `ModelContextProvider.shared` — this avoids cross-context errors when passing model objects between repositories. Repositories auto-save after every mutation. Views and managers never use `FetchDescriptor` or `modelContext` directly — they call repository methods instead.

**`ContactRepository.shared`**
- `find(byUUID:)` → `Contact?`
- `findOrCreate(uuid:displayName:birthday:bio:gradientColors:)` → `Contact?` — upserts and auto-saves
- `delete(_:)` — cascade-deletes interactions, auto-saves

**`BoopInteractionRepository.shared`**
- `create(title:location:timestamp:endTimestamp:contact:pathCoordinates:)` → `BoopInteraction?` — inserts, associates with contact, auto-saves
- `isDuplicate(contactUUID:displayName:timestamp:window:)` → `Bool`
- `findLatest(forContactUUID:)` → `BoopInteraction?`
- `enrichWithSessionData(_:endTimestamp:pathCoordinates:location:)` — updates an existing interaction with BLE session end data, auto-saves

**`UserProfileRepository.shared`**
- `getCurrent()` → `UserProfile?` — fetches most recent profile
- `save(_:)` — inserts/updates and persists

**Initialization (in `boop_iosApp.swift`):**
```swift
ModelContextProvider.shared.setModelContainer(container)
```

**`ModelContextProvider.shared`** — singleton that owns the single shared `ModelContext`. Repositories access it via a computed property (`ModelContextProvider.shared.context`), so no context is passed as an argument.

**Note:** `@Query` in views (e.g. `BoopTimelineView`, `ContactsView`) is still used for reactive reads — repositories are for imperative access from managers and view actions.

#### UserDataStore Actor (`DataStore/UserDataStore.swift`)

A Swift `actor` that wraps UserDefaults access. Its only remaining role is persisting the local device UUID (`com.boop.localDeviceUUID`) used for BLE identity. All profile data (name, birthday, bio, avatar, gradient colors) is stored exclusively in SwiftData.

#### StorageCoordinator (`StorageCoordinator.swift`)

An `actor` that coordinates async initialization of the SwiftData directory. Uses checked continuations to block ModelContainer creation until the storage directory exists, preventing race conditions.

### Bluetooth

#### BluetoothManager (`Bluetooth/BluetoothManager.swift`, `@MainActor`)

Top-level BLE coordinator. Owns the `BluetoothManagerServiceImpl` (central + peripheral) and `UWBManager`.

- `start()` / `stop()` — starts/stops BLE advertising, scanning, and UWB
- `getNearbyDevices()` → `[UUID: DevicePositionCategory]`
- `sendMessage(_:to:)` / `disconnect(from:)` — sends BLE messages to or disconnects specific devices
- `localDeviceUUID` — persisted in UserDefaults, stable across sessions
- Publishes `nearbyDevices` from UWBManager's Combine publisher

#### BluetoothManagerService (`Bluetooth/BluetoothManagerService.swift`)

Implements **dual-mode BLE** — the device acts as both peripheral (advertising) and central (scanning) simultaneously.

**Service UUIDs:**
```
Service:     D3A42A7C-DA0E-4D2C-AAB1-88C77E018A5F
Message:     D3A42A7D-... (.write, .notify)
UWB Token:   D3A42A7E-... (.read, .write)
Token ACK:   D3A42A7F-... (.notify)
```

**Binary Protocol (`BluetoothMessage`):**
```
[UUID: 16 bytes][MessageType: 1 byte][DisplayNameLength: 1 byte]
[DisplayName: variable][PayloadLength: 2 bytes][Payload: variable]
```

**Message Types:**
- `0x01` connectionRequest, `0x02` accept, `0x03` reject, `0x05` disconnect
- `0x06` boop (automatic proximity-triggered boop)
- `0x07` boopRequest (manual boop request, reserved)
- `0x08` presence (name/profile announcement)
- `0x09` stoppedRanging (UWB session ended)

**Delegates:**
- `BluetoothServiceDelegate` — connection events, UWB token exchange
- `BoopDelegate` — boop/request/presence received callbacks

#### UWBManager (`Bluetooth/UWBManager.swift`, `@MainActor`)

**Per-device NISession architecture** — each connected peer gets its own `NISession` instance.

**Distance Thresholds** (defined in `UWBService.swift`):
- ≤ 7cm (0.07m) → `ApproxTouching` (boop range)
- ≤ 100cm (1.0m) → `InRange` (nearby)
- \> 100cm → `OutOfRange`

**Flow:** Discovery tokens are exchanged via BLE characteristics. Once both peers have each other's token, ranging begins via `NINearbyPeerConfiguration`. Distance updates publish to `nearbyDevices: [UUID: DevicePositionCategory]` via Combine.

### LocationManager (`LocationManager.swift`, `@MainActor`)

Tracks device location continuously for path recording during BLE sessions.

**Rolling Buffer:**
- Maintains up to 3,500 coordinate entries with timestamps
- Minimum distance filter: 1.0m between points (prevents GPS noise)
- Accuracy filter: rejects points with horizontalAccuracy <= 0.1

**Public API:**
- `requestPermissionIfNeeded()` — requests when-in-use authorization
- `startTracking()` / `stopTracking()` — manages `CLLocationManager` updates
- `snapshotPath()` → `[CLLocationCoordinate2D]` — full buffer snapshot
- `getLocations(from:to:)` → `[CLLocationCoordinate2D]` — coordinates within a time window (used by BoopManager on session end)
- `currentCoordinate()` → `CLLocationCoordinate2D?` — latest single coordinate
- `reverseGeocodeCurrentLocation()` → `String` — human-readable location name

**Reverse Geocoding:** Periodically (every ~20 new points) reverse-geocodes the latest coordinate and publishes it as `currentLocationName`. Format: "Neighborhood, City" or "Street, City".

### Notifications (`Notifications/`)

Local notification infrastructure for scheduling recurring reminders.

- **`NotificationManager`** — singleton handling `UNUserNotificationCenter` authorization
- **`NotificationScheduler`** — creates/syncs `UNCalendarNotificationTrigger` schedules from `NotificationIntent` models
- **`NotificationBuilder`** — constructs `UNNotificationContent`
- **`NotificationTrigger`** / **`NotificationType`** — trigger kind and cadence definitions

**Weekly Planning Notification:** Scheduled at app startup for Sundays at 5pm (`weekday: 1, hour: 17, minute: 0`).

### BoopManager — Orchestration (`BoopManager.swift`, `@MainActor`)

Central orchestrator tying BLE + UWB + location together. Injected as `@StateObject` at the app root and passed via `@EnvironmentObject`. Delegates all persistence to the repository singletons (`ContactRepository`, `BoopInteractionRepository`).

**Key Published State:**
- `latestBoopEvent: BoopEvent?` — triggers proximity overlay animation on new boops

**Dependencies (injected at app startup):**
- `setLocationManager(_ manager:)` — provides location data for path recording

**Automatic Boop Flow:**
1. `BoopManager` subscribes to `bluetoothManager.nearbyDevices` via Combine
2. `processNearbyDevicesUpdate(_:)` detects a device entering `.ApproxTouching` state
3. If not in cooldown for that peer, sends a `.boop` BLE message automatically
4. `didReceiveBoop(from:displayName:)` calls `ContactRepository.findOrCreate()` + `BoopInteractionRepository.create()`, sets `latestBoopEvent`
5. `BoopRangingView.onChange(of: latestBoopEvent)` shows the boop overlay animation

**BLE Session Tracking:**
- `didDeviceConnect(peripheralUUID:)` — records session start time
- `didDeviceDisconnect(peripheralUUID:)` — triggers `handleSessionEnd()` which:
  1. Retrieves path coordinates from `LocationManager.getLocations(from:to:)` for the session window
  2. If an existing `BoopInteraction` was created during the session, calls `BoopInteractionRepository.enrichWithSessionData()` with `endTimestamp`, `pathCoordinates`, and reverse-geocoded location
  3. If no boop happened but session lasted >= 60 seconds, auto-creates via `BoopInteractionRepository.create()`

**Observer Pattern:** Subscribes to `bluetoothManager.nearbyDevices` publisher via Combine. When a device enters touching range, triggers an automatic boop. On disconnect, enriches or creates interactions with location data.

### View + Model Pattern

#### Navigation Structure

```
boop_iosApp (ModelContainer + BoopManager + LocationManager)
  └─ RootView
       └─ MainTabView
            ├─ Tab 1: BoopTimelineView (clock.fill)
            │    ├─ Toolbar: "+" → AddManualBoopView (sheet)
            │    ├─ @Query BoopInteraction (sorted by timestamp desc)
            │    └─ NavigationLink → BoopInteractionDetailView (with map)
            ├─ Tab 2: BoopRangingView (hand.tap.fill)
            │    └─ Proximity-based auto-boop UI (ProgressView + display name overlay)
            ├─ Tab 3: ContactsView (person.2)
            │    ├─ @Query Contact
            │    └─ NavigationLink → ContactDetailView (navigation push)
            └─ Tab 4: ProfileView (person.crop.circle)
                 ├─ Display mode (gradient bg + profile card with avatar)
                 └─ Edit mode (ProfileSetupView with PhotosPicker, requireAllFields=false)
```

#### State Management Patterns

- **`@Query`** — Views subscribe to SwiftData queries for automatic UI updates when models change
- **Repository singletons** — `ContactRepository.shared`, `BoopInteractionRepository.shared`, `UserProfileRepository.shared` for all imperative data access (inserts, updates, deletes, fetches)
- **`@EnvironmentObject`** — `BoopManager` and `LocationManager` injected at app root, available in all views
- **`@StateObject`** — `BoopManager` and `LocationManager` lifecycle owned by `boop_iosApp`
- **`@Published`** — Manager properties that drive UI (selections, display names, events)
- **`@State`** — Local UI state (sheet presentation, editing mode, form fields)

#### Data Flow: Boop → Timeline

1. UWB detects touching distance → `BoopManager` automatically sends `.boop` BLE message
2. `BoopManager.didReceiveBoop()` → `ContactRepository.findOrCreate()` + `BoopInteractionRepository.create()` (auto-saved), sets `latestBoopEvent`
3. `BoopRangingView.onChange(of: latestBoopEvent)` shows animated boop overlay
4. When BLE device disconnects → `BoopManager.handleSessionEnd()` → `BoopInteractionRepository.enrichWithSessionData()` (auto-saved)
5. `@Query` automatically picks up the new/updated interaction → UI updates

#### Data Flow: Location → Interaction

1. `LocationManager` continuously tracks coordinates into a rolling buffer (up to 3,500 points)
2. On BLE connect, `BoopManager` records `deviceSessionStart[peripheralUUID] = Date()`
3. On BLE disconnect, `BoopManager` calls `locationManager.getLocations(from: sessionStart, to: now)` to get the path
4. `BoopInteractionRepository.enrichWithSessionData()` stores the path + end timestamp (auto-saved)
5. `BoopInteractionDetailView` renders the path on a `Map` with start/end pins and a polyline

#### Card Components

- **`BoopInteractionCard`** — timeline items with title, location, relative time, overlapping thumbnails. Uses `TimelineView(.periodic(from: .now, by: 60))` for auto-refreshing timestamps.
- **`BoopInteractionTimelineBody`** — reusable timeline body (section headers + cards) extracted from `BoopTimelineView`; used by both `BoopTimelineView` and `ContactDetailView`'s boop history section. Also contains `BoopInteractionDetailView` with map display for path coordinates.
- **`ContactInteractionCard`** — contact list items with name, boop count, last boop time
- **`ProfileDisplayCard`** — profile card with avatar thumbnail (from `avatarData`), display name, birthday, and bio
- **`AnimatedMeshGradient`** — 3x3 MeshGradient with configurable wave animation (vertical/horizontal), used for profile backgrounds

### Design System

All design tokens live in `DesignSystem/`. Never hardcode visual values — always use the token enums.

#### Colors — Asset Catalog Color Sets

Colors are defined as **Asset Catalog color sets** in `Assets.xcassets/`, with separate light and dark appearance variants. SwiftUI resolves the correct value automatically based on system appearance — no `@Environment(\.colorScheme)` branching needed.

**How color sets work:** Each `.colorset/Contents.json` has a `colors` array with two entries:
- **No `appearances` key** → default/fallback (serves as light mode)
- **`appearances: [{appearance: "luminosity", value: "dark"}]`** → dark mode override

iOS uses most-specific-match: it checks for an explicit dark match, and falls back to the default entry otherwise.

**Auto-generated accessors:** Xcode auto-generates `Color` extensions from asset catalog color sets. Do NOT manually define `static let` properties on `Color` with the same names — this causes "ambiguous use" build errors. The file `Colors+DesignSystem.swift` only contains the `init(hex:)` helper; color accessors come from the asset catalog.

| Token | Dark Mode | Light Mode | Usage |
|-------|-----------|------------|-------|
| `backgroundPrimary` | #130914 | #fff7fb | Page backgrounds |
| `backgroundSecondary` | #1d0f22 | #ffeaf5 | Card backgrounds |
| `formBackgroundInactive` | #342d39 | #f0e4ed | Form field backgrounds |
| `textPrimary` | #ffffff | #241023 | Primary text |
| `textSecondary` | #f4d9f2 | #6b4a6a | Card titles, subtitles |
| `textMuted` | #b28bb8 | #a184a5 | Section headers, captions |
| `textOnAccent` | #130914 | #ffffff | Text on accent buttons |
| `accentPrimary` | #ff7aa2 | #ff4f8b | Buttons, links, tint |
| `accentSecondary` | #3a1e3f | #ffd4e6 | Selected/highlighted state |
| `accentTertiary` | #4ec8f4 | #4ec8f4 | Secondary accent (same both modes) |
| `statusSuccess` | #30d97a | #2bbf6a | Success messages |
| `statusWarning` | #ffc94a | #ffb020 | Warning messages |
| `statusError` | #ff5c70 | #e5484d | Error messages |

**Adding a new color:**
1. Create `Assets.xcassets/tokenName.colorset/Contents.json` with light (default) and dark entries
2. Use `Color.tokenName` or `.tokenName` in SwiftUI — the accessor is auto-generated
3. Do NOT add a manual `static let` to `Colors+DesignSystem.swift`

#### Typography (`Typography+DesignSystem.swift`)

| Font | Weight | Size | Line Height |
|------|--------|------|-------------|
| `.primary` | Bold | 32pt | 1.1 |
| `.heading1` | Semibold | 28pt | 1.13 |
| `.heading2` | Semibold | 24pt | 1.1 |
| `.heading3` | Medium | 20pt | 1.1 |
| `.subtitle` | Regular | 14pt | 1.1 |

#### Spacing, Radius, Sizes

See [Spacing Values](swift-and-design.md#spacing-values). Corner radii: `sm` 4pt, `md` 8pt, `lg` 12pt, `xl` 16pt.

#### View Modifiers (`ViewModifiers+DesignSystem.swift`)

**Typography:** `.primaryTextStyle()`, `.heading1Style()`, `.heading2Style()`, `.heading3Style()`, `.subtitleStyle()`, `.errorTextStyle()`, `.successTextStyle()`

**Containers:** `.cardStyle()` (backgroundSecondary + cornerRadius.md), `.pageBackground()` (backgroundPrimary), `.sectionContainer()` (standard padding)

**Interactive:** `.iconButtonStyle()` (44pt circle), `.primaryButtonStyle()` (full-width accent button)
