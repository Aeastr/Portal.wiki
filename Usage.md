## Usage

Portal makes it easy to “teleport” views between hierarchies in four simple steps:

1. Wrap your root view in a `PortalContainer`  
2. Mark the source view with `.portalSource(id:)`  
3. Mark the destination view with `.portalDestination(id:)`  
4. Attach `.portalTransition(...)` to drive the animation  

---

### 1. Wrap your root view

```swift
import SwiftUI
import Portal

struct ExampleView: View {
    @State private var showDetail = false

    var body: some View {
        PortalContainer {
            VStack {
                Image("cover")
                    .onTapGesture { showDetail = true }
            }
            .sheet(isPresented: $showDetail) {
                Image("cover")
            }
        }
    }
}
```

---

### 2. Mark the source

The source is the view you want to animate _from_. Give it a unique identifier.

```swift
Image("cover")
    .portalSource(id: "Book1")
    .onTapGesture { showDetail = true }
```

---

### 3. Mark the destination

The destination is the view you want to animate _to_—often inside a sheet, push, or custom container.

```swift
.sheet(isPresented: $showDetail) {
    Image("cover")
        .portalDestination(id: "Book1")
}
```

---

### 4. Attach the transition

Tie it all together with `.portalTransition(...)`. You specify:

- `id`: matches your source/destination  
- `animate`: a `Binding<Bool>` that drives the transition  
- `animation`: a `PortalAnimation` (e.g. `.smooth(duration:)`)  
- `animationDuration`: total duration (required for timing)  
- `delay`: optional start delay  
- a trailing view builder for the floating overlay  

```swift
.portalTransition(
    id: "Book1",
    animate: $showDetail,
    animation: .smooth(duration: 0.6),
    animationDuration: 0.6,
    delay: 0.1
) {
    // This view floats and animates between source & destination
    Image("cover")
}
```

---

### All together

```swift
import SwiftUI
import Portal

struct ExampleView: View {
    @State private var showDetail = false

    var body: some View {
        PortalContainer {
            VStack {
                Image("cover")
                    .portalSource(id: "Book1")
                    .onTapGesture { showDetail = true }
            }
            .sheet(isPresented: $showDetail) {
                Image("cover")
                    .portalDestination(id: "Book1")
            }
            .portalTransition(
                id: "Book1",
                animate: $showDetail,
                animation: .smooth(duration: 0.6),
                animationDuration: 0.6,
                delay: 0.1
            ) {
                Image("cover")
            }
        }
    }
}
```

---

👉 For full API docs, see `Sources/Portal`.  
👉 For more patterns and real-world examples, check out `Sources/Portal/Examples`.

➡️ [Continue to Examples](./Examples)