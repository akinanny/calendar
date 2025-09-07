# AppDelegate

`AppDelegate` conforms to `UIApplicationDelegate` and provides the standard application lifecycle entry points.

## Type

`final class AppDelegate: UIResponder, UIApplicationDelegate`

## Methods

- `application(_:didFinishLaunchingWithOptions:) -> Bool` — Standard launch hook; currently returns `true`.
- `application(_:configurationForConnecting:options:) -> UISceneConfiguration` — Returns the default scene configuration.

## Usage

No special setup is required. Scene management is handled by `SceneDelegate`.