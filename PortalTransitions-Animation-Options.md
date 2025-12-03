# PortalTransitions - Animation Options

Customize how portal transitions animate with custom animations, corner radius interpolation, and layer removal behavior.

## Custom Animation

Pass any SwiftUI `Animation` to control timing and easing:

```swift
.portalTransition(item: $selectedItem, animation: .spring(duration: 0.5)) { item in
    ItemView(item: item)
}

// Or with more control
.portalTransition(
    item: $selectedItem,
    animation: .easeInOut(duration: 0.4)
) { item in
    ItemView(item: item)
}
```

The default animation is `.smooth(duration: 0.3)`.

## Corner Radius

Use `PortalCorners` to animate corner radius from source to destination:

```swift
.portalTransition(
    item: $selectedItem,
    in: PortalCorners(source: 12, destination: 24, style: .continuous)
) { item in
    ItemView(item: item)
}
```

**Parameters:**
- `source` - Corner radius at the start (source position)
- `destination` - Corner radius at the end (destination position)
- `style` - `.circular` (default) or `.continuous` (Apple's smoother curve)

The corner radius animates smoothly between values during the transition.

## Remove Transition

Control how the layer disappears when the transition completes:

```swift
.portalTransition(
    item: $selectedItem,
    transition: .fade  // Layer fades out
) { item in
    ItemView(item: item)
}
```

**Options:**
- `.none` - Layer disappears instantly (default)
- `.fade` - Layer fades out smoothly

## Completion Handler

Get notified when the transition finishes:

```swift
.portalTransition(
    item: $selectedItem,
    completion: { finished in
        if finished {
            // Forward transition completed
        } else {
            // Reverse transition completed
        }
    }
) { item in
    ItemView(item: item)
}
```

## Full Example

```swift
.portalTransition(
    item: $selectedPhoto,
    in: PortalCorners(source: 8, destination: 0, style: .continuous),
    animation: .spring(duration: 0.45, bounce: 0.2),
    transition: .fade,
    completion: { _ in print("Transition complete") }
) { photo in
    AsyncImage(url: photo.thumbnailURL)
}
```
