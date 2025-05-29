# 🧩 React Native Web Mini Guide

---

## What Is React Native Web?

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

Starter template: [https://github.com/vercel/next.js/tree/canary/examples/with-react-native-web](https://github.com/vercel/next.js/tree/canary/examples/with-react-native-web)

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

## 🧰 Common UI Patterns

### 📍 Button

```tsx
import { Pressable, Text, StyleSheet } from 'react-native';

export default function MyButton({ onPress }) {
  return (
    <Pressable style={styles.button} onPress={onPress}>
      <Text style={styles.text}>Click Me</Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  button: {
    padding: 12,
    backgroundColor: '#6366f1',
    borderRadius: 6,
  },
  text: {
    color: '#fff',
    textAlign: 'center',
    fontWeight: 'bold',
  },
});
```

---

### 📍 Form with TextInput

```tsx
import { View, TextInput, Button, Alert, StyleSheet } from 'react-native';
import { useState } from 'react';

export default function Form() {
  const [name, setName] = useState('');

  return (
    <View style={styles.form}>
      <TextInput
        style={styles.input}
        placeholder="Enter your name"
        value={name}
        onChangeText={setName}
      />
      <Button title="Submit" onPress={() => Alert.alert(`Hello, ${name}`)} />
    </View>
  );
}

const styles = StyleSheet.create({
  form: {
    gap: 12,
    padding: 16,
  },
  input: {
    padding: 12,
    borderColor: '#ccc',
    borderWidth: 1,
    borderRadius: 4,
  },
});
```

---

### 📍 Modal

```tsx
import { Modal, View, Text, Button, StyleSheet } from 'react-native';
import { useState } from 'react';

export default function MyModalExample() {
  const [visible, setVisible] = useState(false);

  return (
    <View style={styles.wrapper}>
      <Button title="Open Modal" onPress={() => setVisible(true)} />
      <Modal
        visible={visible}
        transparent
        animationType="slide"
        onRequestClose={() => setVisible(false)}
      >
        <View style={styles.modalContainer}>
          <View style={styles.modalContent}>
            <Text>This is a modal!</Text>
            <Button title="Close" onPress={() => setVisible(false)} />
          </View>
        </View>
      </Modal>
    </View>
  );
}

const styles = StyleSheet.create({
  wrapper: {
    padding: 20,
  },
  modalContainer: {
    flex: 1,
    justifyContent: 'center',
    backgroundColor: '#00000088',
  },
  modalContent: {
    margin: 20,
    padding: 20,
    backgroundColor: '#fff',
    borderRadius: 8,
    elevation: 5,
  },
});
```

---

## 🧪 Try It Online

* [Snack by Expo](https://snack.expo.dev)
* [Expo Web Example](https://expo.dev/templates/blank?platform=web)
* [React Native Web Docs](https://necolas.github.io/react-native-web/)

---

## ✅ Summary

React Native Web lets you **share your mobile UI code on the web** with minimal changes. It's best suited for apps where mobile is the priority, but you want some or full web support without starting over.

---

> Want even more examples? Add sections for lists, tabs, drawers, gestures, or responsive layouts!
