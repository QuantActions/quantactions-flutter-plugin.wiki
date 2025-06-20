This is a collection of known integration issues and how to solve them

## [iOS] Conflict between the QuantActions keyboard extension and flavors in iOS

Thanks to the people at [YOUTH](https://www.youth-healthtech.com/) that found the solution to this issue.
This text has been adapted from the original [post](https://youthai.notion.site/BrainAware-Keyboard-Integration-Technical-Challenges-Resolution-Report-2105a55c73d7804ab9dde6e21c33bf73?pvs=143)

### 🧠 Overview

This document outlines the challenges faced during the integration of the **QuantActions Keyboard** into our iOS project built using Flutter, highlights the root cause of the issue, describes temporary and final solutions, and proposes a cleaner and more maintainable architecture moving forward.

### ❗ Problem Statement

While integrating the **QuantActions Keyboard** module into our iOS Flutter project, the following error consistently occurred during the build process:

```jsx
'Flutter/Flutter.h' file not found
```

This error prevents the successful compilation of the app whenever the QuantActions Keyboard target is added.

### 🔧 Temporary Workaround

To bypass the error temporarily, the following steps were taken:

1. Navigate to:
    
    ```
    Xcode → Target → Keyboard Extension → Build Settings → Objective-C Bridging Header
    ```
    
2. If `Runner-Bridging-Header.h` is listed there, **remove** it.
3. Remove the `Keyboard Extension` target and delete its entry from the `Podfile`.
4. Run the app — it should now compile and launch successfully.
5. Re-add the `Keyboard Extension` target in Xcode (`+` → Add Target).
6. Re-add `Keyboard Extension` in the `Podfile`.
7. Run `pod install`.
8. Build and run the app again.

### ⚠️ Drawback

This workaround is **not persistent**. Once `flutter clean` is executed, the same `'Flutter/Flutter.h' not found` error resurfaces. This requires repeating the entire workaround every time, which is inefficient and error-prone for production workflows.

### 🔍 Investigation & Reengineering

A deep investigation into the issue revealed that the root cause was related to our **flavor-based configuration architecture**. Here's what we uncovered:

#### Our Previous Setup

- We implemented Flutter flavors using:
    - Separate `.xcconfig` files per flavor
    - Separate `.entitlements` files per flavor
    - Custom build phases for targeting resources
- With **7 flavors**, this led to:
    - 21 `.xcconfig` files (Debug, Release, and Base for each)
    - 21 `.entitlements` files
- Each file had to be manually linked to specific targets and build phases in Xcode.

#### Problems Caused

- **Complexity**: The flavor-specific setup introduced unnecessary complexity, duplication, and confusion.
- **Inconsistency**: The `Keyboard Extension` target sometimes failed to resolve the correct header paths due to inconsistently linked `.xcconfig` or `.entitlements` files.
- **Fragile Build Phases**: Extra logic added in the build phases made it harder to debug and maintain the build pipeline.
- **Header Resolution Failures**: Even with the correct search paths defined, the compiler sometimes failed to locate `Flutter/Flutter.h`, especially when switching between flavors.

### ✅ Final Solution

#### Simplification Strategy

To resolve the issue sustainably, we **restructured and simplified** our flavor implementation:

- Removed:
    - All extra `.xcconfig` and `.entitlements` files
    - All flavor-specific build phases
- Replaced with:
    - A **single unified** `.xcconfig` and `.entitlements` file where possible
    - Simplified Podfile and target definitions
    - Cleaned up target dependencies and header search paths

#### Key Learnings

- Using a large number of flavor-specific config files is **not scalable** for complex targets like QuantActions Keyboard Extension.
- Keeping the architecture simple not only resolves header lookup issues but also improves maintainability.
- It's better to drive flavor differentiation through Dart-level configurations and only fall back to native-level configuration when absolutely required.

### 🔚 Conclusion

The `'Flutter/Flutter.h' file not found` error was a **symptom** of a deeper architectural problem in our flavor implementation. By simplifying the structure and avoiding over-configuration in the native layer, we achieved:

- Stable integration of QuantActions Keyboard
- Faster and more reliable builds
- Significantly reduced configuration overhead

### 📌 Recommendations

1. Avoid duplicating native config files per flavor unless absolutely required.
2. Use runtime Dart-level configurations for flavor differences.
3. Document native targets and dependency integrations with precise instructions.
4. Automate flavor and build configurations using tools like `flutter_flavorizr` where possible.
5. Reassess current flavor strategy to ensure scalability with future integrations.
