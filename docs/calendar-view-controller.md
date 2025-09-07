# CalendarViewController

`CalendarViewController` is the main screen of CalendarApp. It subclasses `DayViewController` from CalendarKit and implements data-source and delegate methods to display and edit calendar events backed by EventKit.

## Public Interface

- Class: `CalendarViewController: DayViewController, EKEventEditViewDelegate`
- Key overrides:
  - `viewDidLoad()`
  - `viewWillAppear(_:)`
  - `eventsForDate(_:) -> [EventDescriptor]`
  - `dayViewDidSelectEventView(_:)`
  - `dayView(dayView:didLongPressTimelineAt:)`
  - `dayViewDidLongPressEventView(_:)`
  - `dayView(dayView:didUpdate:)`
  - `dayView(dayView:didTapTimelineAt:)`
  - `dayViewDidBeginDragging(dayView:)`
- Delegate:
  - `eventEditViewController(_:didCompleteWith:)` (from `EKEventEditViewDelegate`)

## Responsibilities

- Requests calendar permission and initializes `EKEventStore`
- Supplies events for a given day to CalendarKit
- Presents details for selected events using `EKEventViewController`
- Supports creating, dragging, and resizing events and saving them to EventKit
- Presents `EKEventEditViewController` for editing

## Usage

Present inside a navigation controller (see `SceneDelegate`):

```swift
let controller = CalendarViewController()
let nav = UINavigationController(rootViewController: controller)
window?.rootViewController = nav
window?.makeKeyAndVisible()
```

Ensure your `Info.plist` includes `NSCalendarsUsageDescription`.

## Key Method: eventsForDate

```swift
override func eventsForDate(_ date: Date) -> [EventDescriptor] {
  let startDate = date
  var oneDay = DateComponents(); oneDay.day = 1
  let endDate = calendar.date(byAdding: oneDay, to: startDate)!
  let predicate = eventStore.predicateForEvents(withStart: startDate,
                                                end: endDate,
                                                calendars: nil)
  let eventKitEvents = eventStore.events(matching: predicate)
  return eventKitEvents.map(EKWrapper.init)
}
```

## Interactions

- Long-press on timeline to create a new event
- Drag edges to resize; drag body to move
- Tap an event to view details
- Editing a newly created event opens `EKEventEditViewController`

## Requirements

- iOS 14+
- Calendar access (full access on iOS 17+, `.event` on earlier iOS)
- CalendarKit integrated in the project