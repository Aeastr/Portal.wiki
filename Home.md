# Portal

Element transitions across navigation contexts, scroll-based flowing headers, and view mirroring for SwiftUI.

## Modules

Portal is split into three independent modules. Import only what you need.

### PortalTransitions

Animate views between navigation contexts — sheets, navigation stacks, tabs — using a floating overlay layer.

- **iOS 17+**
- Uses standard SwiftUI APIs
- Safe for App Store

Start with [[Basic Usage|PortalTransitions-Basic-Usage]] to set up your first transition.

### PortalHeaders

Scroll-based header transitions that flow into the navigation bar, similar to Music or Photos.

- **iOS 18+**
- Uses advanced scroll tracking APIs
- Safe for App Store

Start with [[Basic Usage|PortalHeaders-Basic-Usage]] to create a flowing header.

### _PortalPrivate

Same API as PortalTransitions, but uses Apple's private `_UIPortalView` for true view mirroring instead of layer snapshots.

- **iOS 17+**
- Uses private UIKit API (obfuscated)
- **May be rejected by App Store Review**

See [[Overview|_PortalPrivate]] for usage and important disclaimers.

## Installation

```swift
dependencies: [
    .package(url: "https://github.com/Aeastr/Portal", from: "4.0.0")
]
```

Then import the module you need:

```swift
import PortalTransitions  // Element transitions
import PortalHeaders      // Flowing headers
import _PortalPrivate     // View mirroring (private API)
```

## Quick Links

- [[How Portal Transitions Work|PortalTransitions-How-It-Works]]
- [[Animation Options|PortalTransitions-Animation-Options]]
- [[Group Animations|PortalTransitions-Group-Animations]]
- [[Header Snapping Behavior|PortalHeaders-Snapping-Behavior]]
