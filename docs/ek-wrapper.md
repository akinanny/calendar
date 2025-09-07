# EKWrapper

`EKWrapper` adapts EventKit's `EKEvent` to CalendarKit's `EventDescriptor` so CalendarKit can render and edit events.

## Type

`final class EKWrapper: EventDescriptor`

## Initializer

- `init(eventKitEvent: EKEvent)` — Wrap an existing `EKEvent`.

## Properties

- `dateInterval: DateInterval` — Start/end dates; reads/writes underlying `EKEvent`.
- `isAllDay: Bool` — All-day flag; proxied to `EKEvent`.
- `text: String` — Title; proxied to `EKEvent.title`.
- `attributedText: NSAttributedString?` — Optional rich text for rendering.
- `lineBreakMode: NSLineBreakMode?`
- `color: UIColor` — Derived from the event's calendar color.
- `backgroundColor: UIColor` — Dynamic background used by CalendarKit.
- `textColor: UIColor` — Dynamic text color used by CalendarKit.
- `font: UIFont` — Rendering font.
- `editedEvent: EventDescriptor?` — When set, switches to editing colors.
- `ekEvent: EKEvent` — Underlying EventKit event (read-only outside of the wrapper's API).

## Methods

- `makeEditable() -> Self` — Returns an editable clone and sets `editedEvent` to the original.
- `commitEditing()` — Commits edited fields (currently `dateInterval`) back to `editedEvent`.

## Example

```swift
let store = EKEventStore()
let ek = EKEvent(eventStore: store)
ek.title = "Team Sync"
ek.startDate = Date()
ek.endDate = Calendar.current.date(byAdding: .hour, value: 1, to: ek.startDate)!
ek.calendar = store.defaultCalendarForNewEvents

let descriptor = EKWrapper(eventKitEvent: ek)
// Pass `descriptor` to CalendarKit views or data sources
```

## Notes

- Colors automatically adjust for light/dark modes via dynamic colors.
- Use EventKit APIs to persist changes made to `ekEvent`.