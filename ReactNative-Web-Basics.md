# 🧩 React Native Web Mini Guide

A quick primer on building **cross-platform apps** using **React Native** and running them on the **Web**.

Inspired by [Component Party](https://component.party), but for React Native Web.

---

## 🏁 What Is React Native Web?

React Native Web brings React Native components (`<View>`, `<Text>`, etc.) to the browser by mapping them to HTML + CSS equivalents.

This allows **sharing most of your React Native code** across:
- ✅ iOS
- ✅ Android
- ✅ Web

---

## ⚙️ Basic Setup

### Option 1: Expo (Recommended for getting started)
```bash
npx create-expo-app my-app
cd my-app
npm run web
```

> Expo automatically includes React Native Web and supports web out of the box.

### Option 2: Next.js + React Native Web (Custom setup)

You can manually wire React Native into a Next.js app using Babel, Webpack, and `react-native-web`.

Docs: [https://necolas.github.io/react-native-web/docs/](https://necolas.github.io/react-native-web/docs/)

---

## 🧱 Core Components

| React Native   | Web Equivalent       |
| -------------- | -------------------- |
| `<View>`       | `<div>`              |
| `<Text>`       | `<span>` or `<p>`    |
| `<ScrollView>` | `<div>` (scrollable) |
| `<Image>`      | `<img>`              |
| `<TextInput>`  | `<input>`            |
| `<Pressable>`  | `<button>` / `<div>` |

All styled using **StyleSheet or className** (via NativeWind).

---

## ✨ Basic Example

```tsx
import { View, Text, StyleSheet } from 'react-native';

export default function App() {
  return (
    <View style={styles.container}>
      <Text style={styles.heading}>Hello from React Native Web!</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: '#fefefe',
  },
  heading: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#444',
  },
});
```

---

## 🎨 Styling Options

### Option 1: `StyleSheet.create()`

Standard RN style declaration (JavaScript object):

```js
const styles = StyleSheet.create({
  box: {
    padding: 10,
    backgroundColor: 'blue',
  },
});
```

### Option 2: NativeWind (Tailwind for RN)

```bash
npm install nativewind
```

```tsx
<View className="p-4 bg-blue-500">
  <Text className="text-white">Tailwind in React Native!</Text>
</View>
```

> Add `nativewind` to `babel.config.js` for it to work.

---

## 📲 Navigation

Use [`react-navigation`](https://reactnavigation.org) for mobile and [`next/router`](https://nextjs.org/docs/api-reference/next/router) or `expo-router` for web.

> For full web routing, consider `expo-router` with Expo.

---

## 📦 Shared Code Patterns

* **Business Logic** (validation, state, utils): 100% shared  
* **UI Components**: 80–100% shared using `react-native-web`  
* **Navigation / Platform-Specific Code**:  
  Use:

  ```ts
  import { Platform } from 'react-native';

  if (Platform.OS === 'web') {
    // Do something web-specific
  }
  ```

---

## ⚠️ Gotchas & Limitations

* No access to DOM APIs (`document`, `window`, etc.)
* Some native modules don’t work on web
* You may need responsive layout tweaks for web/tablet
* Animations and gestures may need platform-specific configs

---

## 🛠 Tools and Libraries

| Tool               | Purpose                              |
| ------------------ | ------------------------------------ |
| `react-native-web` | Web platform support                 |
| `expo`             | Cross-platform dev/build environment |
| `nativewind`       | Tailwind-style styling               |
| `react-navigation` | Routing/navigation for mobile        |
| `expo-router`      | File-based routing (mobile + web)    |

---

## 🧪 Try It Online

* [Snack by Expo](https://snack.expo.dev)
* [Expo Web Example](https://expo.dev/templates/blank?platform=web)
* [React Native Web Docs](https://necolas.github.io/react-native-web/)

---

## ✅ Summary

React Native Web lets you **share your mobile UI code on the web** with minimal changes. It's best suited for apps where mobile is the priority, but you want some or full web support without starting over.

---

> Want more examples? Add a section below like "How to make a button", "How to use a form", etc.
