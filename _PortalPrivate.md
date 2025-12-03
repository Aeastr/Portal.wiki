# _PortalPrivate

**Note:** This module uses private UIKit APIs. Class names are obfuscated at compile-time.

`_PortalPrivate` provides the same API as PortalTransitions but uses Apple's private `_UIPortalView` for true view mirroring instead of layer snapshots.

## Differences from PortalTransitions

| | PortalTransitions | _PortalPrivate |
|---|---|---|
| **Implementation** | Layer snapshots | `_UIPortalView` mirroring |
| **State preservation** | Snapshot at transition start | Live view instance |
| **View size** | Can differ between source/dest | Must match at source/dest |
| **API type** | Public SwiftUI APIs | Private UIKit API (obfuscated) |

## Usage

Same API as PortalTransitions - just swap the import:

```swift
import _PortalPrivate

// Source
PortalPrivate(id: "item") {
    MyView()
}

// Destination
PortalPrivateDestination(id: "item")

// Transition modifier
.portalPrivateTransition(item: $selectedItem)
```

## Obfuscation

Class names are obfuscated at compile-time using the [Obfuscate](https://github.com/Aeastr/Obfuscate) macro. The string is converted to a base64-encoded byte array during compilation and decoded at runtime, preventing direct string matching in the binary.
