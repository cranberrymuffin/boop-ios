# Date and time formatting

### Timeline Header Implementation

**File:** `Components/BoopInteractionTimelineBody.swift`

The timeline uses `RelativeDateTimeFormatter` for dynamic, user-friendly time displays:

```swift
private let relativeDateFormatter: RelativeDateTimeFormatter = {
    let formatter = RelativeDateTimeFormatter()
    formatter.unitsStyle = .full  // "2 hours ago" vs "2 hr. ago"
    return formatter
}()

private func headerText(for date: Date) -> String {
    let text = getFormattedTimestamp(for: date)
    let sanitized = text.trimmingCharacters(in: .whitespaces).lowercased()
    let words = sanitized.components(separatedBy: .whitespaces)

    // Group minute-level timestamps under "Last Hour"
    if words.contains(where: { $0.contains("minute") }) {
        return "Last Hour"
    }
    // Group hour-level timestamps under "Today"
    if words.contains(where: { $0.contains("hour") }) {
        return "Today"
    }

    return text.capitalized
}
```

### Key Principles

**✅ DO:**
- Use `RelativeDateTimeFormatter` for relative time strings ("2 hours ago", "yesterday")
- Calculate headers **per-item** as you iterate through data
- Let the formatter choose appropriate units automatically
- Sanitize output to group fine-grained units if needed
- Show headers only when transitioning between different time periods
- Let SwiftUI re-renders handle updates (no manual timers needed)

**❌ DON'T:**
- Don't pre-group timestamps into fixed buckets/dictionaries (causes stale headers)
- Don't use `Date.RelativeFormatStyle` if you need granularity control (no `allowedUnits` property)
- Don't calculate bucketed timestamps (start-of-day, start-of-week, etc.)
- Don't use manual refresh timers unless absolutely necessary
- Don't use `DateComponentsFormatter` for relative time (it's for durations)

### Why Dynamic Calculation?

**Problem:** If you pre-group "12 minutes ago" and "25 minutes ago" into separate dictionary keys, they'll stay separate even as time passes, creating fragmented headers.

**Solution:** Calculate headers on every render:
1. Iterate through sorted items sequentially
2. Calculate header for current item
3. Compare with previous item's header
4. Show header only if different from previous

This ensures:
- Headers stay current as time passes
- "Just now" transitions to "5 minutes ago" to "Today" naturally
- No stale "17 hours ago" headers for recent items
- Proper grouping as time periods change

### Formatter Options

**`RelativeDateTimeFormatter`** (Recommended for timeline headers)
- **Pros:** Full control, localized, automatic unit selection
- **Cons:** No built-in granularity control (use string matching to group units)
- **Properties:** `unitsStyle`, `dateTimeStyle`, `formattingContext`

**`Date.RelativeFormatStyle`** (Simpler but less flexible)
- **Pros:** Modern Swift API, concise syntax
- **Cons:** No `allowedUnits` property, always shows largest unit only
- **Usage:** `date.formatted(.relative(presentation: .named))`

**`DateComponentsFormatter`** (For durations, not relative time)
- **Pros:** Good for intervals (e.g., "2h 30m")
- **Cons:** Not designed for "ago" formatting
- **Usage:** Countdown timers, elapsed time displays
