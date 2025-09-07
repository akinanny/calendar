# SceneDelegate

`SceneDelegate` configures the app window and root navigation stack.

## Type

`final class SceneDelegate: UIResponder, UIWindowSceneDelegate`

## Key Method

- `scene(_:willConnectTo:options:)` — Creates a `UIWindow`, embeds `CalendarViewController` in a `UINavigationController`, and makes it key and visible. Applies a basic `UINavigationBarAppearance`.

## Example (from implementation)

```swift
guard let windowScene = (scene as? UIWindowScene) else { return }
window = UIWindow(frame: windowScene.coordinateSpace.bounds)
window?.windowScene = windowScene
let root = CalendarViewController()
let nav = UINavigationController(rootViewController: root)
window?.rootViewController = nav
window?.makeKeyAndVisible()
```

## Notes

- The navigation bar appearance is configured to use an opaque background with no shadow.