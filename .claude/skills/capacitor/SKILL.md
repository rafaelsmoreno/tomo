---
name: capacitor
description: Capacitor mobile reference — native bridge, plugin API, iOS/Android config parity, and build workflow. Use when working on mobile features.
---

# Capacitor Reference

## Project Structure

```
capacitor.config.ts        # App ID, server URL, plugins config
android/                   # Android Studio project (auto-generated)
ios/                       # Xcode project (auto-generated)
dist/ or build/            # Web app build output (copied to native)
```

## Core Workflow

```bash
npx cap sync                # copy web build + update native plugins (most common)
npx cap copy                # copy web assets only (no plugin sync)
npx cap open android        # open in Android Studio
npx cap open ios            # open in Xcode
npx cap run android         # build and deploy to device/emulator
npx cap run ios             # build and deploy to simulator
```

**Always run `npm run build` before `npx cap sync`** — Capacitor copies the built output.

## Platform Detection

```typescript
import { Capacitor } from '@capacitor/core';

if (Capacitor.isNativePlatform()) {
  // Mobile-specific code
}

const platform = Capacitor.getPlatform(); // 'web' | 'android' | 'ios'
```

## Official Plugins

### Filesystem
```typescript
import { Filesystem, Directory, Encoding } from '@capacitor/filesystem';

// Write
await Filesystem.writeFile({
  path: 'data/state.json',
  data: JSON.stringify(state),
  directory: Directory.Data,
  encoding: Encoding.UTF8
});

// Read
const result = await Filesystem.readFile({
  path: 'data/state.json',
  directory: Directory.Data,
  encoding: Encoding.UTF8
});
```

### Preferences (key-value storage)
```typescript
import { Preferences } from '@capacitor/preferences';
await Preferences.set({ key: 'theme', value: 'dark' });
const { value } = await Preferences.get({ key: 'theme' });
```

### Other Key Plugins
- `@capacitor/haptics` — vibration feedback
- `@capacitor/status-bar` — style, color, visibility
- `@capacitor/splash-screen` — show/hide, auto-hide configuration
- `@capacitor/app` — app state, back button handler, URL handling
- `@capacitor/keyboard` — show/hide events, scroll behavior
- `@capacitor/share` — native share sheet
- `@capacitor/camera` — photo capture and gallery access

## Custom Native Plugins

1. Define TypeScript interface
2. Implement in Swift (iOS) and Kotlin/Java (Android)
3. Register in the plugin bridge
4. Use `@capacitor/core` `registerPlugin` to connect

## Platform Parity Checklist

- **File paths:** case-sensitive on Android/iOS (not always on web)
- **Status bar:** iOS has safe area insets; Android has different behavior
- **Back button:** Android only (handle via `@capacitor/app` `backButton` listener)
- **Keyboard:** iOS pushes content up by default; Android resizes viewport
- **Permissions:** runtime permissions differ (camera, storage, location)
- **Deep linking:** configure in both `AndroidManifest.xml` and `Info.plist`

## Configuration

```typescript
// capacitor.config.ts
import type { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  appId: 'com.example.app',
  appName: 'App Name',
  webDir: 'dist',
  server: {
    // url: 'http://192.168.1.100:5173', // uncomment for live reload dev
  },
  plugins: {
    SplashScreen: { launchAutoHide: false },
    StatusBar: { style: 'dark' }
  }
};
export default config;
```

## Live Reload (Development)

1. Set `server.url` in `capacitor.config.ts` to local dev server IP
2. Device must be on same network as dev machine
3. Run `npx cap sync` then build in IDE
4. **Remove `server.url` before production builds**

## Production Build

1. `npm run build` — build web app
2. `npx cap sync` — sync to native projects
3. Open in IDE: `npx cap open android` / `npx cap open ios`
4. Build signed release:
   - **Android:** Generate keystore, configure in `build.gradle`, build signed APK/AAB
   - **iOS:** Configure provisioning profiles in Xcode, archive and upload

## Common Pitfalls

- Forgetting `npx cap sync` after adding a plugin (plugin not available at runtime)
- `server.url` left in config for production builds (app tries to connect to dev server)
- File paths that work on web but fail on mobile (sandboxed filesystem)
- Plugin permissions not requested at runtime (Android 6+, iOS always)
- CSS viewport units (`vh`) behave differently with virtual keyboards
