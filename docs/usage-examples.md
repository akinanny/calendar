# Usage Examples

This page provides end-to-end examples of using CalendarApp components.

## Presenting the Calendar

```swift
// SceneDelegate.swift
let controller = CalendarViewController()
let nav = UINavigationController(rootViewController: controller)
window?.rootViewController = nav
window?.makeKeyAndVisible()
```

## Requesting Calendar Access

Access is requested automatically by `CalendarViewController` in `viewDidLoad()`. Ensure `Info.plist` contains:

- `NSCalendarsUsageDescription`: Reason for accessing the user's calendar

## Creating a New Event via UI

- Long-press on a desired time in the day timeline
- Adjust start/end by dragging
- Release to create; editing UI appears for newly created events

## Mapping EventKit to CalendarKit

```swift
let store = EKEventStore()
let ek = EKEvent(eventStore: store)
ek.title = "Standup"
ek.calendar = store.defaultCalendarForNewEvents
let descriptor = EKWrapper(eventKitEvent: ek)
// Provide `descriptor` to CalendarKit views if building custom flows
```

## Viewing and Editing an Event

- Tap an event to push `EKEventViewController` with details
- Edit an event to open `EKEventEditViewController`

## Saving Changes

`CalendarViewController` saves updates to moved/resized events via `EKEventStore.save(_:span:)`.

## Troubleshooting

- If events are not visible, confirm calendar permission is granted in Settings
- Ensure calendars contain events for the selected day
- Verify CalendarKit is resolved via Swift Package Manager