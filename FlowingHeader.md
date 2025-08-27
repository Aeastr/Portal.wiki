# FlowingHeader

**PortalFlowingHeader** provides smooth, scroll-based transitions where header content flows from the scroll view into the navigation bar as you scroll. Perfect for creating polished, native-feeling iOS experiences.

## Demo

![FlowingHeader Demo](demo.gif)

## Overview

FlowingHeader creates elegant transitions where:
- Header icons/images scale and move to the navigation bar
- Bundle images (using `Image("name")`) can flow to the navigation bar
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

FlowingHeader follows SwiftUI conventions with multiple initializer patterns, similar to `Button`:

### Text-Only Header

The simplest header with just title and subtitle:

```swift
NavigationStack {
    ScrollView {
        FlowingHeaderView("Settings", subtitle: "Manage your preferences")
        
        // Your content here
        SettingsList()
    }
    .flowingHeaderDestination("Settings")
}
.flowingHeader("Settings")
```

### System Image Header

Add an SF Symbol icon:

```swift
NavigationStack {
    ScrollView {
        FlowingHeaderView(
            "Favorites",
            systemImage: "star.fill", 
            subtitle: "Your starred items"
        )
        .tint(.yellow)  // Use standard SwiftUI tinting!
        
        ForEach(items) { item in
            ItemRow(item: item)
        }
    }
    .flowingHeaderDestination("Favorites")
}
.flowingHeader("Favorites")
```

### Image Header

Add a custom image from your app bundle:

```swift
NavigationStack {
    ScrollView {
        FlowingHeaderView(
            "Gallery",
            image: Image("patina"), 
            subtitle: "Your collection"
        )
        
        ForEach(items) { item in
            ItemRow(item: item)
        }
    }
    .flowingHeaderDestination("Gallery")
}
.flowingHeader("Gallery")
```


### Custom View Header  

For complex headers with custom layouts:

```swift
NavigationStack {
    ScrollView {
        FlowingHeaderView("Profile", subtitle: "Account settings") {
            UserAvatar(user: currentUser, size: 100)
        }
        .padding(.horizontal, 24)
        .padding(.vertical, 20)
        
        ProfileSettingsView()
    }
    .flowingHeaderDestination("Profile") {
        // Use lightweight placeholder - it's just for anchor positioning
        Color.clear.frame(width: 32, height: 32)
    }
}
.flowingHeader("Profile", customView: AnyView(UserAvatarSmall()))
```

## Flow Control

FlowingHeader supports fine-grained control over which elements animate to the navigation bar:

### Title Only (Static Header Content)
```swift
// Title flows, header content stays static during scroll
.flowingHeader("Settings")
```

### Title + System Image Flow
```swift
// Both title and icon flow to navigation bar
.flowingHeader("Messages", systemImage: "message.fill")
```

### Title + Image Flow
```swift
// Both title and image flow to navigation bar
.flowingHeader("Gallery", image: Image("patina"))
```

**Note:** When using images, they automatically resize and scale during transition. The image maintains its aspect ratio while transitioning from the header size to the navigation bar size.

### Title + Custom View Flow  
```swift
// Both title and custom view flow to navigation bar
.flowingHeader("Profile", customView: AnyView(UserAvatarSmall()))
```

The presence or absence of `systemImage`/`image`/`customView` parameters in `.flowingHeader()` determines what flows to the navigation bar.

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

Use standard SwiftUI modifiers as shown in the examples:

```swift
FlowingHeaderView("Messages", systemImage: "message.circle.fill", subtitle: "Stay connected")
    .tint(.green)                   // Icon color
    .padding(.horizontal, 24)       // Horizontal spacing
    .padding(.vertical, 20)         // Vertical spacing
```

### Progressive Enhancement

Start simple and add complexity as needed:

```swift
// Start with basics (text-only)
FlowingHeaderView("Settings", subtitle: "Manage your preferences")

// Add a system icon
FlowingHeaderView("Photos", systemImage: "camera.fill", subtitle: "Your memories")

// Add a bundle image
FlowingHeaderView("Gallery", image: Image("patina"), subtitle: "Your collection")

// Add styling
FlowingHeaderView("Messages", systemImage: "message.circle.fill", subtitle: "Stay connected")
    .tint(.green)
    .padding(.horizontal, 24)
    .padding(.vertical, 20)

// Or go fully custom
FlowingHeaderView("Profile", subtitle: "Your account") {
    UserAvatar(user: user, size: 100)
}
```

## Examples

All examples below correspond to working implementations in `FlowingHeaderExample.swift`:

### Dynamic Multi-Style Example

Based on `FlowingHeaderMultiStyleExample` - demonstrates runtime switching between different header styles:

```swift
NavigationStack {
    ScrollView {
        // Dynamic header that changes based on user selection
        Group {
            switch selectedStyle {
            case .textOnly:
                FlowingHeaderView("Dynamic Header", subtitle: "Text only style")
            case .withIcon:
                FlowingHeaderView("Dynamic Header", systemImage: "sparkles", subtitle: "With system icon")
                    .tint(.pink)
            case .withCustom:
                FlowingHeaderView("Dynamic Header", subtitle: "With custom view") {
                    GradientCircle(colors: [.purple, .pink])
                }
            }
        }
        .animation(.smooth(duration: 0.3), value: selectedStyle)
        
        // Style picker allows users to switch between modes
        Picker("Header Style", selection: $selectedStyle) {
            Text("Text Only").tag(HeaderStyle.textOnly)
            Text("With Icon").tag(HeaderStyle.withIcon) 
            Text("Custom View").tag(HeaderStyle.withCustom)
        }
        .pickerStyle(.segmented)
    }
    .flowingHeaderDestination("Dynamic Header") {
        if selectedStyle == .withCustom {
            GradientCircle(colors: [.purple, .pink]).frame(width: 32, height: 32)
        }
    }
}
.flowingHeader("Dynamic Header", 
    systemImage: headerStyle == .withIcon ? "sparkles" : nil,
    image: headerStyle == .withImage ? Image("patina") : nil,
    customView: headerStyle == .withCustom ? AnyView(GradientCircle(colors: [.purple, .pink])) : nil
)
```

### Photo Gallery (Static Header)

Based on `PortalFlowingHeaderExample_FlowingHeaderExample`:

```swift
NavigationStack {
    ScrollView {
        FlowingHeaderView(
            "Photos",
            systemImage: "camera.fill", 
            subtitle: "\(photos.count) memories captured"
        )
        .tint(.purple)
        .padding(.horizontal, 24)
        .padding(.vertical, 24)
        
        // Filter tags and photo grid...
        LazyVGrid(columns: Array(repeating: GridItem(.flexible(), spacing: 8), count: 3), spacing: 8) {
            ForEach(filteredPhotos) { photo in
                PhotoGridItem(photo: photo)
            }
        }
    }
    .flowingHeaderDestination("Photos")
}
.flowingHeader("Photos") // Icon stays static, only title flows
```

### Messages App (Flowing Icon)

Based on `PortalFlowingHeaderExample_FlowingHeaderFlowingIconExample`:

```swift
NavigationStack {
    ScrollView {
        FlowingHeaderView(
            "Messages",
            systemImage: "message.circle.fill",
            subtitle: "\(messages.count) conversations"
        )
        .tint(.green)
        .padding(.horizontal, 24)
        .padding(.vertical, 24)
        
        ForEach(messages) { message in
            MessageRow(message: message)
        }
    }
    .flowingHeaderDestination("Messages", systemImage: "message.circle.fill")
}
.flowingHeader("Messages", systemImage: "message.circle.fill") // Both title and icon flow
```

### Profile with Custom Avatar

Based on `PortalFlowingHeaderExample_FlowingHeaderCustomViewExample`:

```swift
NavigationStack {
    ScrollView {
        FlowingHeaderView(user.name, subtitle: user.bio) {
            UserAvatar(user: user, size: 100)
        }
        .padding(.horizontal, 24)
        .padding(.vertical, 24)
        
        // Stats and settings sections...
        StatsSection(stats: stats)
        SettingsSection(title: "Account") {
            SettingsRow(title: "Personal Information", subtitle: "Update your details", icon: "person.circle", color: .blue)
            // More settings...
        }
    }
    .flowingHeaderDestination(user.name) {
        UserAvatar(user: user, size: 32)
    }
}
.flowingHeader(user.name, customView: AnyView(UserAvatar(user: user)))
```

### Gallery with Image

Using the Image API for custom images with flowing transition:

```swift
NavigationStack {
    ScrollView {
        FlowingHeaderView("Gallery", image: Image("patina"), subtitle: "Your art collection")
            .padding(.horizontal, 24)
            .padding(.vertical, 24)
        
        LazyVGrid(columns: Array(repeating: GridItem(.flexible(), spacing: 8), count: 2), spacing: 8) {
            ForEach(artworks) { artwork in
                ArtworkCard(artwork: artwork)
            }
        }
    }
    .flowingHeaderDestination("Gallery", image: Image("patina"))
}
.flowingHeader("Gallery", image: Image("patina"))
```

### Text-Only Header

Based on `PortalFlowingHeaderExample_FlowingHeaderTextOnlyExample`:

```swift
NavigationStack {
    ScrollView {
        FlowingHeaderView("Settings", subtitle: "Manage your preferences")
            .padding(.horizontal, 24)
            .padding(.vertical, 24)
        
        SettingsSection(title: "General") {
            SettingsRow(title: "Notifications", subtitle: "Manage alerts", icon: "bell", color: .orange)
            SettingsRow(title: "Privacy", subtitle: "Security settings", icon: "lock", color: .blue)
        }
    }
    .flowingHeaderDestination("Settings")
}
.flowingHeader("Settings") // Only title flows
```

## Advanced Usage

### Dynamic Header Switching

FlowingHeader supports runtime switching between different header styles. This allows you to dynamically change between text-only, system images, custom images, and custom views based on app state:

```swift
@State private var headerStyle: HeaderStyle = .textOnly

NavigationStack {
    ScrollView {
        // Header changes based on selected style
        Group {
            switch headerStyle {
            case .textOnly:
                FlowingHeaderView("Dynamic Header", subtitle: "Text only style")
            case .withIcon:
                FlowingHeaderView("Dynamic Header", systemImage: "sparkles", subtitle: "With system icon")
                    .tint(.pink)
            case .withImage:
                FlowingHeaderView("Dynamic Header", image: Image("patina"), subtitle: "With custom image")
            case .withCustom:
                FlowingHeaderView("Dynamic Header", subtitle: "With custom view") {
                    GradientCircle(colors: [.purple, .pink])
                }
            }
        }
        .animation(.smooth(duration: 0.3), value: headerStyle)
        
        // Style picker and content...
    }
    .flowingHeaderDestination("Dynamic Header") {
        // Conditionally provide destination views
        if headerStyle == .withCustom {
            GradientCircle(colors: [.purple, .pink]).frame(width: 32, height: 32)
        }
    }
    .flowingHeaderDestination("Dynamic Header",
        systemImage: headerStyle == .withIcon ? "sparkles" : nil,
        image: headerStyle == .withImage ? Image("patina") : nil
    ) {
        if headerStyle == .withCustom {
            GradientCircle(colors: [.purple, .pink]).frame(width: 32, height: 32)
        }
    }
}
.flowingHeader("Dynamic Header", 
    systemImage: headerStyle == .withIcon ? "sparkles" : nil,
    image: headerStyle == .withImage ? Image("patina") : nil,
    customView: headerStyle == .withCustom ? AnyView(GradientCircle(colors: [.purple, .pink])) : nil
)
```

**Key Points for Dynamic Switching:**
- Use `Group` with conditional logic to switch header content  
- Add `.animation()` to smooth transitions between styles
- Use the multi-parameter `.flowingHeader()` variant with optional parameters for dynamic content
- Match destination anchors using the multi-parameter `.flowingHeaderDestination()` variant
- **Never apply sizing constraints (`.frame()`) to views inside `.flowingHeader()` - size is determined by source and destination anchor bounds**
- **Sizing is allowed in source (FlowingHeaderView content) and destination (.flowingHeaderDestination content), but NOT in .flowingHeader() modifier**
- Priority order for multiple parameters: customView > image > systemImage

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
    viewModel.categoryName,
    systemImage: viewModel.categoryIcon, 
    subtitle: "\(viewModel.items.count) items"
)
.tint(viewModel.categoryColor)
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

### Lightweight Placeholders

For custom view destinations, use lightweight placeholders since they're invisible and only serve as anchor points:

```swift
// ✅ Good - Lightweight placeholder
.flowingHeaderDestination("Profile") {
    Color.clear.frame(width: 32, height: 32)
}
.flowingHeader("Profile", customView: AnyView(UserAvatar()))

// ❌ Avoid - Heavy view rendered invisibly
.flowingHeaderDestination("Profile") {
    ComplexUserProfileView(user: user) // Waste of resources
}
```

The destination views are completely invisible (`opacity(0)`) and only used for anchor positioning, so simple geometric placeholders work perfectly.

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
