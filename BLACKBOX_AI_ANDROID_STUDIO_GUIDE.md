# How to Use Blackbox AI in Android Studio — Complete Guide

> A step-by-step guide covering installation, configuration, features, keyboard shortcuts, and best practices for using Blackbox AI in Android Studio.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Installation](#2-installation)
3. [Account Setup & Configuration](#3-account-setup--configuration)
4. [Key Features](#4-key-features)
5. [Keyboard Shortcuts](#5-keyboard-shortcuts)
6. [Usage Examples for Android Development](#6-usage-examples-for-android-development)
7. [Code Generation Tips & Best Practices](#7-code-generation-tips--best-practices)
8. [Troubleshooting](#8-troubleshooting)
9. [Resources](#9-resources)

---

## 1. Prerequisites

Before installing Blackbox AI, ensure you have:

| Requirement              | Details                                                    |
|--------------------------|------------------------------------------------------------|
| **Android Studio**       | Version 2023.1.1 (Hedgehog) or later                      |
| **Java**                 | Java 11+ (bundled with Android Studio)                     |
| **Gradle**               | 8.0+ (for full compatibility)                              |
| **Internet Connection**  | Required for AI processing and plugin download              |
| **Blackbox AI Account**  | Free or Pro — create at [blackbox.ai](https://blackbox.ai) |

---

## 2. Installation

### Method A — Install from JetBrains Marketplace (Recommended)

1. **Open Android Studio** and load any project (or stay on the Welcome screen).

2. **Open Settings:**
   - **Windows / Linux:** `File → Settings`
   - **macOS:** `Android Studio → Settings`

3. **Navigate to Plugins:**
   - In the left sidebar, click **Plugins**.

4. **Search the Marketplace:**
   - Click the **Marketplace** tab at the top.
   - Type **"Blackbox AI"** in the search bar and press Enter.

5. **Install:**
   - Click the **Blackbox AI** result (by Blackbox AI Inc.).
   - Click the **Install** button.
   - Wait for the download to complete (1–5 minutes).

6. **Restart the IDE:**
   - When prompted, click **Restart IDE**.
   - Android Studio will close and reopen automatically.

### Method B — Install from Disk (Manual)

Use this if the plugin doesn't appear in the Marketplace:

1. Download the `.zip` plugin file from the [JetBrains Plugin Repository](https://plugins.jetbrains.com/plugin/28902-blackbox).
2. In Android Studio, go to `Settings → Plugins`.
3. Click the **⚙ Gear icon** → **Install Plugin from Disk…**
4. Select the downloaded `.zip` file.
5. Restart Android Studio.

---

## 3. Account Setup & Configuration

### Sign In

After restarting Android Studio:

1. Open the Blackbox AI panel:
   - **Via Menu:** `View → Tool Windows → Blackbox AI`
   - **Via Context Menu:** Right-click in the editor → `Blackbox AI → Chat`
2. Sign in with your Blackbox AI account credentials.
3. If you don't have an account, create one at [blackbox.ai](https://blackbox.ai).

### Configure Preferences

Go to `Settings → Tools → Blackbox AI` to customize:

| Setting                    | Description                                          |
|----------------------------|------------------------------------------------------|
| **Enable Autocompletion**  | Toggle real-time AI code suggestions on/off          |
| **Inline Suggestions**     | Show AI suggestions directly in the editor           |
| **Chat Panel Position**    | Dock the chat window left, right, or bottom          |
| **Model Selection**        | Choose AI model (Pro users get advanced models)      |
| **Privacy Settings**       | Control what code data is sent for AI processing     |

---

## 4. Key Features

### 4.1 Real-Time Code Completion

Blackbox AI provides intelligent, context-aware autocompletion as you type. It goes beyond standard IDE completions by understanding your entire file context and suggesting full functions, classes, or code blocks.

```
// Start typing and Blackbox suggests the rest:
fun fetchUserData(userId: String) {
    // Blackbox suggests: viewModelScope.launch, repository call, error handling...
}
```

### 4.2 Code Chat (In-IDE AI Assistant)

An interactive chat panel inside Android Studio where you can:

- Ask questions about your code in natural language
- Request code generation for specific tasks
- Get explanations of complex code blocks
- Ask for refactoring suggestions
- Use voice commands for hands-free coding

### 4.3 Code Generation from Prompts

Highlight code or place your cursor, then prompt Blackbox to generate:

- Boilerplate code (Activities, Fragments, ViewModels, Adapters)
- UI components (Jetpack Compose or XML layouts)
- Database layers (Room entities, DAOs, repositories)
- Network layers (Retrofit services, interceptors)
- Test classes (JUnit, MockK, Espresso)

### 4.4 Code Explanation & Documentation

- Select any code block → Right-click → **Blackbox AI → Explain Code**
- Automatically generates inline documentation and KDoc/Javadoc comments
- Helps onboard to unfamiliar codebases quickly

### 4.5 Debugging Assistance

- Paste error logs into the chat → get step-by-step fix suggestions
- Proactive error prediction and warnings during development
- Gradle build error diagnosis and resolution

### 4.6 Web Search Integration

- Search documentation, Stack Overflow, and API references directly from the IDE
- No need to switch to a browser for quick lookups

### 4.7 Multimodal Input (Pro)

- Upload UI mockup screenshots or Figma wireframes
- Blackbox generates corresponding Compose or XML layout code

---

## 5. Keyboard Shortcuts

### Blackbox AI Plugin Shortcuts

| Action                          | Windows / Linux          | macOS                    |
|---------------------------------|--------------------------|--------------------------|
| Trigger inline AI suggestion    | `Alt + \`                | `Option + \`             |
| Open Blackbox Chat panel        | `Ctrl + Alt + B`         | `Cmd + Option + B`       |
| Accept/expand AI suggestion     | `Ctrl + Shift + `` `     | `Cmd + Shift + `` `      |
| Generate code from selection    | `Ctrl + Alt + Shift + B` | `Cmd + Option + Shift + B` |
| Open Blackbox via Find Action   | `Ctrl + Shift + A` → type "Blackbox" | `Cmd + Shift + A` → type "Blackbox" |

### Essential Android Studio Shortcuts (Pairs Well with Blackbox)

| Action                     | Windows / Linux       | macOS              |
|----------------------------|-----------------------|--------------------|
| Basic code completion      | `Ctrl + Space`        | `Cmd + Space`      |
| Smart completion           | `Ctrl + Shift + Space`| `Cmd + Shift + Space` |
| Quick fix / intentions     | `Alt + Enter`         | `Option + Enter`   |
| Reformat code              | `Ctrl + Alt + L`      | `Cmd + Option + L` |
| Generate code menu         | `Alt + Insert`        | `Cmd + N`          |
| Find action                | `Ctrl + Shift + A`    | `Cmd + Shift + A`  |
| Run app                    | `Shift + F10`         | `Ctrl + R`         |
| Debug app                  | `Shift + F9`          | `Ctrl + D`         |
| Go to declaration          | `Ctrl + B`            | `Cmd + B`          |
| Refactor / Rename          | `Ctrl + Shift + R`    | `Cmd + Shift + R`  |

> **Tip:** Customize shortcuts in `Settings → Keymap`. Search for "Blackbox" to see all available actions.

---

## 6. Usage Examples for Android Development

### Example 1 — Generate a Jetpack Compose Screen

**In the Blackbox Chat panel, type:**

```
Generate a Jetpack Compose login screen with:
- Email and password TextFields with validation
- Material3 theming
- MVVM architecture with Hilt injection
- Firebase Authentication integration
- Loading state with CircularProgressIndicator
- Error handling with Snackbar
Target: minSdk 24, compileSdk 35
```

### Example 2 — Convert XML Layout to Compose

**Select your XML layout code, then press `Alt + \` and type:**

```
Convert this XML layout to Jetpack Compose using Material3 components.
Preserve all click listeners and data bindings.
```

### Example 3 — Generate Room Database Layer

**In the chat panel:**

```
Create a complete Room database setup for a "Task" entity with:
- Entity with fields: id (auto-generate), title, description, isCompleted, createdAt
- DAO with CRUD operations using Flow for reactive queries
- Database class with singleton pattern
- Repository class with coroutine support
```

### Example 4 — Debug a Gradle Error

**Paste the error into chat:**

```
Debug this Gradle sync error:

Could not resolve com.google.firebase:firebase-bom:33.0.0
> Could not get resource 'https://dl.google.com/...'

My project uses AGP 8.5, Kotlin 2.0, and targets API 35.
```

### Example 5 — Generate Unit Tests

**Select a class, then use Blackbox:**

```
Generate unit tests for this Repository class using:
- JUnit 5
- MockK for mocking
- Turbine for Flow testing
- Cover all edge cases including error states
```

### Example 6 — Optimize Performance

**Select a RecyclerView adapter and prompt:**

```
Optimize this RecyclerView adapter:
- Implement DiffUtil with async diff calculation
- Add view type support for headers and items
- Use ViewBinding instead of findViewById
- Support 1000+ items efficiently
```

---

## 7. Code Generation Tips & Best Practices

### Write Specific Prompts

| ❌ Vague Prompt                | ✅ Specific Prompt                                                |
|-------------------------------|------------------------------------------------------------------|
| "Make a login screen"         | "Generate Jetpack Compose login UI with MVVM, Hilt, Firebase Auth, Material3 theme" |
| "Create a database"           | "Create Room database for User entity with DAO, repository, and Flow-based queries" |
| "Fix this error"              | "Fix this NullPointerException in ViewBinding when fragment view is destroyed" |

### Workflow Best Practices

1. **Chain Prompts:** Generate boilerplate first, then refine incrementally.
   - Step 1: "Generate a ViewModel for user profile"
   - Step 2: "Add error handling with sealed class UiState"
   - Step 3: "Add unit tests for all states"

2. **Provide Context:** Paste existing code when asking for extensions or modifications.

3. **Specify API Levels:** Always include `minSdk` and `targetSdk` to avoid deprecated API suggestions.

4. **Review AI Output:** Always review generated code for:
   - Security issues (SQL injection, hardcoded secrets)
   - Performance concerns (main thread blocking, memory leaks)
   - API compatibility with your min SDK

5. **Use with Live Templates:** Combine Android Studio's built-in templates (e.g., type `comp` for `@Composable`) with Blackbox expansion for maximum speed.

6. **Run Lint After Generation:** Press `Ctrl + Alt + I` to run inspections on AI-generated code.

7. **Reformat Generated Code:** Press `Ctrl + Alt + L` to ensure consistent formatting.

---

## 8. Troubleshooting

### Plugin Not Found in Marketplace

- **Update Android Studio** to the latest version: `Help → Check for Updates`
- Try the manual installation method (Method B above)
- Ensure you're searching for **"Blackbox AI"** (exact name)

### Plugin Compatibility Error

- Verify your Android Studio version is 2023.1.1+
- Update Gradle to 8.0+ in your project's `gradle-wrapper.properties`
- Check the plugin page for version compatibility notes

### AI Suggestions Not Appearing

- Verify the plugin is enabled: `Settings → Plugins → Installed` → check Blackbox AI is toggled on
- Check your internet connection (AI processing requires connectivity)
- Ensure you're signed in to your Blackbox AI account
- Disable conflicting AI plugins (e.g., GitHub Copilot, JetBrains AI Assistant)

### Performance Issues / IDE Lag

- Disable other AI plugins to avoid conflicts
- Increase IDE memory: `Help → Change Memory Settings` → set to 4096 MB+
- Clear caches: `File → Invalidate Caches and Restart`

### API Key / Subscription Issues

- Verify your subscription status at [blackbox.ai](https://blackbox.ai)
- Free tier has usage limits — upgrade to Pro for unlimited access
- Re-authenticate: Sign out and sign back in from the plugin panel

### Startup Errors

- Clear cache: `File → Invalidate Caches and Restart`
- Check logs: `Help → Show Log in Explorer/Finder`
- Reinstall the plugin if errors persist

---

## 9. Resources

| Resource                     | Link                                                              |
|------------------------------|-------------------------------------------------------------------|
| **Blackbox AI Website**      | [blackbox.ai](https://www.blackbox.ai)                           |
| **Blackbox AI Documentation**| [docs.blackbox.ai](https://docs.blackbox.ai)                     |
| **JetBrains Plugin Page**    | [plugins.jetbrains.com/plugin/28902-blackbox](https://plugins.jetbrains.com/plugin/28902-blackbox) |
| **Blackbox AI Features**     | [blackbox.ai/features](https://www.blackbox.ai/features)         |
| **Android Studio Download**  | [developer.android.com/studio](https://developer.android.com/studio) |
| **Blackbox AI Reddit**       | [r/BlackboxAI_](https://www.reddit.com/r/BlackboxAI_/)           |

---

## Quick Start Checklist

- [ ] Android Studio 2023.1.1+ installed
- [ ] Blackbox AI plugin installed from Marketplace
- [ ] IDE restarted after installation
- [ ] Signed in with Blackbox AI account
- [ ] Autocompletion enabled in `Settings → Tools → Blackbox AI`
- [ ] Tested with `Alt + \` on a Kotlin/Java file
- [ ] Chat panel opened with `Ctrl + Alt + B`

---

*Guide created on February 15, 2026. For the latest information, visit [blackbox.ai](https://www.blackbox.ai) and the [JetBrains Plugin Page](https://plugins.jetbrains.com/plugin/28902-blackbox).*
