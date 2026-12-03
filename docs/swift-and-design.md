## Swift 6 & Language Features

### Strict Concurrency

The project uses Swift 6 language mode with strict concurrency checking.

**Key Patterns:**
- `@MainActor` for UI-related classes (`BoopManager`, `BluetoothManager`, `LocationManager`)
- Swift `actor` for thread-safe data access (`UserDataStore`, `StorageCoordinator`)
- `@MainActor` closures for UI updates from background threads
- `nonisolated` delegate methods with `Task { @MainActor in ... }` for CoreLocation callbacks

### SwiftData with @Model Macro

**Critical Rule:** All stored properties in `@Model` classes must be `var`, never `let`.

**Why:** The `@Model` macro generates property wrappers for observation and persistence tracking, which requires mutable properties even if values never change at runtime.

**Common Error:**
```
Cannot expand accessor macro on variable declared with 'let';
this is an error in the Swift 6 language mode
```

**Fix:**
```swift
@Model
final class Contact {
    var uuid: UUID  // ✅ Use var, even though UUID won't change
    var displayName: String

    // NOT: let uuid: UUID  ❌
}
```

### Unused Parameter Warnings

When using `onChange(of:)` modifiers, replace unused parameters with `_`:

```swift
// ❌ Lint warning
.onChange(of: someValue) { oldValue, newValue in
    handleChange(newValue)
}

// ✅ No warning
.onChange(of: someValue) { _, newValue in
    handleChange(newValue)
}
```

## Design System Details

### Spacing Values

**File:** `DesignSystem/Spacing+DesignSystem.swift`

```swift
Spacing.none  // 0pt
Spacing.xs    // 4pt
Spacing.sm    // 8pt
Spacing.md    // 12pt
Spacing.lg    // 16pt
Spacing.xl    // 20pt
```

**Usage Guidelines:**
- Card padding: `Spacing.lg` (16pt)
- Vertical spacing between cards: `Spacing.md` (12pt)
- Section header padding: `.horizontal(Spacing.lg)` + `.vertical(Spacing.md)`
- Always use design system values, never hardcoded numbers

### View Modifiers

**File:** `DesignSystem/ViewModifiers+DesignSystem.swift`

```swift
.heading1Style()        // Large section headers
.heading2Style()        // Subsection headers
.heading3Style()        // Detail view subtitles
.primaryTextStyle()     // Main page titles
.cardStyle()            // Card backgrounds and styling
.pageBackground()       // Page-level background color
```

### Component Patterns

**Cards:**
- Use `BoopInteractionCard` for timeline items
- Use `ContactInteractionCard` for contact list items
- Always apply `.padding(.horizontal, Spacing.lg)` to cards in lists
- Add vertical spacing via `LazyVStack(spacing: Spacing.md)`

**Lists:**
- Use `LazyVStack` for large scrollable lists
- Set `spacing` parameter for vertical gaps
- Apply horizontal padding to individual items, not the stack

## Common Development Tasks

### Adding a New View

1. Create SwiftUI view file in appropriate location
2. Use design system spacing/colors (never hardcode values)
3. Add `@Query` for SwiftData models if needed
4. Apply standard view modifiers (`.pageBackground()`, etc.)
5. Add to navigation structure (tab, sheet, or NavigationLink)

### Working with SwiftData

1. Define models with `@Model` macro in `Model/PersistentModel/`
2. Use `var` for all stored properties (even UUIDs)
3. Set up relationships with `@Relationship` attribute
4. Use `@Query` in views for reactive reads
5. Use repository singletons for imperative access (inserts, updates, deletes, fetches)
6. Never use `@Environment(\.modelContext)` or raw `FetchDescriptor` in views or managers — route through repositories

### Handling Boop Events

Persistence is handled via repository singletons (not direct `modelContext` access):
1. `BoopManager.didReceiveBoop()` → `ContactRepository.findOrCreate()` + `BoopInteractionRepository.create()` (auto-saved)
2. On BLE disconnect, `BoopManager.handleSessionEnd()` → `BoopInteractionRepository.enrichWithSessionData()` (auto-saved)
3. If no boop happened during a session but it lasted >= 60 seconds, `BoopInteractionRepository.create()` auto-creates one
4. `BoopRangingView` observes `latestBoopEvent` only for overlay animation display
5. SwiftData automatically updates all `@Query` views (e.g. `BoopTimelineView`)
