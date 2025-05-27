# 📱 React Native Basics – Getting Started

Welcome to React Native! This guide will help you (and your team) quickly understand how to get up and running with mobile app development using React Native.

---

## 🚀 What is React Native?

React Native is a JavaScript framework for building mobile apps for **iOS** and **Android** using **React**. It allows you to write your app in JavaScript and render it using native components.

---

## 🛠️ Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) (LTS version recommended)
- [Git](https://git-scm.com/)
- [Watchman](https://facebook.github.io/watchman/) (macOS only)
- [Java JDK](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html) (for Android development)
- Android Studio (for Android emulator and SDK)
- Xcode (macOS only, for iOS development)

Install Expo CLI (easier for beginners):

```bash
npm install -g expo-cli
````

---

## ⚙️ Setting Up a New Project

Using Expo (recommended for fast development):

```bash
npx create-expo-app MyFirstApp
cd MyFirstApp
npm start
```

This will start the development server. From here:

* Press `a` to open Android emulator.
* Press `i` to open iOS simulator (macOS only).
* Or scan the QR code with your phone using the Expo Go app.

---

## 📁 Project Structure

Typical Expo project structure:

```
MyFirstApp/
├── App.js              # Entry point
├── assets/             # Images, fonts, etc.
├── node_modules/       # Dependencies
├── package.json        # Project metadata and scripts
└── ...
```

---

## 🧱 Core Components

React Native provides basic building blocks for UI:

* `View`: Like a `<div>`
* `Text`: For displaying text
* `Image`: For images
* `ScrollView`: For scrollable content
* `TextInput`: For input fields
* `Button`: For simple buttons

Example:

```jsx
import { View, Text, Button } from 'react-native';

export default function App() {
  return (
    <View style={{ padding: 20 }}>
      <Text>Hello, React Native!</Text>
      <Button title="Press me" onPress={() => alert('Hello!')} />
    </View>
  );
}
```

---

## 🎨 Styling with `StyleSheet`

React Native uses a CSS-like API in JavaScript:

```jsx
import { StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  container: {
    padding: 10,
    backgroundColor: '#f0f0f0',
  },
});
```

Apply styles via `style={styles.container}`.

---

## 🔄 Hot Reloading

While developing:

* Changes are updated instantly.
* Press `r` in terminal or use the "Refresh" option in the app.

---

## 📦 Installing Packages

You can use most React-compatible packages:

```bash
npm install axios
```

Some React Native-specific ones:

```bash
npm install react-navigation
npm install @react-native-async-storage/async-storage
```

---

## 📲 Running on a Device

* Install **Expo Go** from App Store / Play Store
* Scan the QR code in the terminal/web dashboard

For advanced/native projects, you’ll need:

```bash
npx react-native run-android
npx react-native run-ios
```

---

## 🧠 Tips for Beginners

* Use [[Snack](https://snack.expo.dev/)](https://snack.expo.dev) for quick testing in browser.
* Use `console.log()` to debug.
* Stick with Expo unless you really need native modules.
* React Native is **not web** – components and behavior are different.

---

## 📚 Resources

* Official Docs: [https://reactnative.dev/](https://reactnative.dev/)
* Expo Docs: [https://docs.expo.dev/](https://docs.expo.dev/)
* React Native Cheatsheet: [https://github.com/vhpoet/react-native-styling-cheat-sheet](https://github.com/vhpoet/react-native-styling-cheat-sheet)

---

## ✅ Next Steps

* [ ] Install Expo CLI
* [ ] Create your first app
* [ ] Explore components (`View`, `Text`, `Image`)
* [ ] Learn about navigation
* [ ] Try building a simple login screen

---