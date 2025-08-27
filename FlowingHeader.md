# FlowingHeader

**PortalFlowingHeader** provides smooth, scroll-based transitions where header content flows from the scroll view into the navigation bar as you scroll. Perfect for creating polished, native-feeling iOS experiences.

## Overview

FlowingHeader creates elegant transitions where:
- Header icons/images scale and move to the navigation bar
- Titles smoothly transition from large header text to navigation bar titles
- Custom views animate between positions with proper scaling
- Everything responds naturally to scroll gestures with momentum

## Requirements

- **iOS 18.0+** (uses advanced scroll tracking APIs)
- **Swift 6.0+**

## Installation

Add PortalFlowingHeader to your project:

```swift
import PortalFlowingHeader
```

## Basic Usage

### Icon-Based Header

The simplest setup uses an SF Symbol icon:

```swift
NavigationStack {
    ScrollView {
        FlowingHeaderView(
            icon: "star.fill",
            title: "Favorites",
            subtitle: "Your starred items"
        )
        
        // Your scroll content here
        ForEach(items) { item in
            ItemRow(item: item)
        }
    }
    .flowingHeaderDestination("Favorites")
}
.flowingHeader("Favorites")
```

### Custom View Header  

For more complex headers with avatars, images, or custom layouts:

```swift
NavigationStack {
    ScrollView {
        FlowingHeaderView(
            customView: ProfileAvatar(user: currentUser),
            title: "Profile", 
            subtitle: "Account settings"
        )
        
        // Profile content
        ProfileSettingsView()
    }
    .flowingHeaderDestination("Profile") {
        ProfileAvatar(user: currentUser)
    }
}
.flowingHeader("Profile", customView: ProfileAvatar(user: currentUser))
```

## Architecture

FlowingHeader uses a three-part system similar to Portal's approach:

1. **Source** - `FlowingHeaderView` provides the starting position and content
2. **Transition** - `.flowingHeader()` tracks scroll and animates between positions  
3. **Destination** - `.flowingHeaderDestination()` creates invisible anchors in the navigation bar

### Modifier Placement

**Critical:** The modifiers must be placed correctly for the system to work:

```swift
NavigationStack {           // ← Navigation container
    ScrollView { ... }      
        .flowingHeaderDestination()  // ← Inside nav stack
}
.flowingHeader()            // ← Outside nav stack
```

## Customization

### Transition Timing

Control when and how the transition occurs:

```swift
.flowingHeader(
    "Title",
    transitionStartOffset: -30,  // Start transition 30pts after scroll begins
    transitionRange: 60          // Transition over 60pts of scroll
)
```

### Header Styling

Customize the header appearance:

```swift
FlowingHeaderView(
    icon: "heart.fill",
    title: "Loved Items",
    subtitle: "Your favorites",
    iconSize: 72,                    // Larger icon
    gradientColor1: .pink,           // Custom gradient
    gradientColor2: .purple,
    verticalPadding: 20             // More spacing
)
```

## Examples

### Photo Gallery

```swift
struct PhotoGallery: View {
    @State private var photos: [Photo] = []
    
    var body: some View {
        NavigationStack {
            ScrollView {
                FlowingHeaderView(
                    customView: GalleryThumbnail(),
                    title: "Photos",
                    subtitle: "\(photos.count) memories"
                )
                
                LazyVGrid(columns: columns) {
                    ForEach(photos) { photo in
                        PhotoThumbnail(photo: photo)
                    }
                }
            }
            .flowingHeaderDestination("Photos") {
                GalleryThumbnail()
            }
        }
        .flowingHeader("Photos", customView: GalleryThumbnail())
    }
}
```

### Settings Screen

```swift
struct SettingsView: View {
    var body: some View {
        NavigationStack {
            ScrollView {
                FlowingHeaderView(
                    icon: "gear",
                    title: "Settings",
                    subtitle: "Customize your experience"
                )
                
                SettingsSection("Account") {
                    SettingsRow("Profile", icon: "person")
                    SettingsRow("Privacy", icon: "lock")
                }
                
                SettingsSection("Appearance") {
                    SettingsRow("Theme", icon: "paintbrush")
                    SettingsRow("Font Size", icon: "textformat")
                }
            }
            .flowingHeaderDestination("Settings")
        }
        .flowingHeader("Settings")
    }
}
```

## Advanced Usage

### Multiple Headers

For complex screens with multiple sections:

```swift
ScrollView {
    // Main header
    FlowingHeaderView(
        customView: UserProfile(),
        title: "Dashboard", 
        subtitle: "Welcome back"
    )
    
    // Section headers (non-flowing)
    SectionHeader("Recent Activity")
    ActivityFeed()
    
    SectionHeader("Quick Actions") 
    ActionGrid()
}
.flowingHeaderDestination("Dashboard") { UserProfile() }
```

### Dynamic Content

Headers that update based on data:

```swift
FlowingHeaderView(
    icon: viewModel.categoryIcon,
    title: viewModel.categoryName,
    subtitle: "\(viewModel.items.count) items"
)
```

## Limitations

### Navigation Stack Compatibility

FlowingHeader works best with **simple NavigationStack hierarchies**. It may have issues with:

- **Navigation pushes** (`.navigationDestination`) - The header system can become confused when navigating between views
- **Complex navigation hierarchies** - Deep navigation stacks may break anchor tracking
- **Modal presentations over navigation** - Sheets and fullscreen covers can disrupt the header system

**Recommended approach:**
```swift
// ✅ Good - Simple navigation
NavigationStack {
    ScrollView { ... }
    .flowingHeaderDestination("Title")
}
.flowingHeader("Title")

// ⚠️ Problematic - May break on navigation
NavigationStack {
    ScrollView { ... }
    .navigationDestination(for: Item.self) { item in
        DetailView(item: item)  // Header may not work properly here
    }
    .flowingHeaderDestination("Title")
}
.flowingHeader("Title")
```

**Workarounds:**
- Use FlowingHeader only on root/main views in your navigation hierarchy
- Disable FlowingHeader when deep navigation is required

### Other Limitations

- **iOS 18+ only** - Uses scroll tracking APIs not available in earlier versions
- **ScrollView dependent** - Designed specifically for ScrollView, may not work with List in all cases
- **Single header per view** - Multiple FlowingHeaders in one view are not supported
- **Performance with complex custom views** - Very complex custom views may cause frame drops

## Performance Notes

- Headers are optimized for smooth 120fps scrolling
- Anchor calculations are cached during scroll
- Custom views should be lightweight for best performance
- Large images should use async loading

## Troubleshooting

### Header Not Animating

1. **Check modifier placement** - `.flowingHeader()` must be outside `NavigationStack`
2. **Verify title matching** - Titles in all three places must be identical
3. **Ensure iOS 18+** - FlowingHeader requires iOS 18.0 or later
4. **Navigation conflicts** - Remove FlowingHeader from views with `.navigationDestination`

### Header Breaks After Navigation

This is a **known limitation**. FlowingHeader may stop working after:
- Navigating with `.navigationDestination`
- Pushing/popping views in NavigationStack
- Presenting modals over navigation views

**Solutions:**
- Use FlowingHeader only on root views
- Switch to Portal's core transitions for navigation scenarios
- Recreate the header system after navigation if needed

### Jerky Animations

- Reduce custom view complexity
- Use `.drawingGroup()` for complex custom views
- Ensure consistent frame rates

### Custom View Sizing Issues  

- Custom views should have intrinsic content size
- Use `.frame()` to constrain dimensions if needed
- Test with various screen sizes

## See Also

- [Portal Core Documentation](./Usage) - For view-to-view transitions
- [Examples](./Examples) - More Portal usage patterns
- [How Portal Works](./How-Portal-Works) - Understanding the anchor system
