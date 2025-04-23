### How Portal Differs from SwiftUI’s Matched Transitions

**Portal** and SwiftUI’s `matchedTransitionSource`/`navigationTransition` both enable animated transitions between views, but they serve different purposes and create distinct effects:

- **SwiftUI’s matched transitions** (`matchedTransitionSource`, `navigationTransition`):  
  These are designed for zoom-style or morphing animations, where elements smoothly transform between views—think of an image zooming from a grid into a detail view.

- **Portal:**  
  Portal focuses on standard sheet or navigation push transitions, but with a twist: you can animate a specific element from the root screen as it moves into the destination. Instead of a zoom or morph, you get a regular sheet or push animation, with a shared element visually “traveling” between screens.

https://github.com/user-attachments/assets/786db50e-dd67-495e-bdbb-3b70e1250c37

**In summary:**  
- Use SwiftUI’s matched transitions for zoom/morph effects between views.  
- Use Portal when you want a standard sheet or push, but with a shared element animating from one screen to another.

Check out the video for a side-by-side comparison of the effects!