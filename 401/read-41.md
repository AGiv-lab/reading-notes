# Reading 41: React Native

## WHY — Why Use React Native?

React Native allows developers to build mobile applications for Android and iOS using JavaScript and React.

Developers can share much of their code between platforms instead of creating completely separate applications.

## WHAT — React Native

### 1. Name three Core Components.

- **View:** A container used to organize, position, and style components.
- **Text:** Displays and styles text on the screen.
- **Image:** Displays visual content such as photographs, illustrations, logos, and image-based icons from local files or remote URLs.

### 2. What problem does React Native solve?

React Native allows developers to create mobile applications using React while accessing native platform capabilities.

It is called native because its components are backed by native Android and iOS interface elements. 

React Native allows developers to integrate mobile-specific capabilities such as cameras, GPS, touch gestures, microphones, haptic feedback, motion sensors, biometric authentication, Bluetooth connectivity, and accessibility features.

Not all devices contain every sensor, and some capabilities require additional libraries, native configuration, or user permissions. 

### 3. What are the building blocks of a React Native app?

React Native applications use reusable components (buttons), jsx, props, state (remembering shopping cart totals), Hooks (useState), native views, and platform APIs.

### 4. How does React Native compare to a React web app?

Both use React concepts such as components, JSX, props, and state.

React web applications use HTML elements and browser APIs, while React Native uses native components and mobile platform APIs.

## HOW — Expo

### 1. What solution does Expo provide?

Expo provides tools and libraries that simplify developing, testing, building, and distributing React Native applications.

### 2. What is the Expo workflow?

The Expo workflow provides tools that manage much of the complexity involved in mobile development.

### 3. What is the difference between React Native and Expo?

React Native is the framework (pre built code) used to build native mobile applications. Expo is a collection of tools and services that simplifies working with React Native.

## Expo Snack

### What does Snack allow you to do?

Expo Snack is a browser-based development environment where developers can write, preview, test, and share React Native code without configuring a complete local development environment.

## Ejecting from Expo

### 1. What does eject mean?

Historically, ejecting meant moving from Expo's managed workflow to directly managing native Android and iOS project files. Eject is an older term, it was depreciated in 2022. (npx expo prebuild)

Modern Expo uses tools such as Prebuild and development builds instead of the older eject workflow.

### 2. When should you not eject?

Avoid taking on manual native configuration when Expo's existing tools and libraries already meet your application's requirements.

### 3. Why might you choose to eject?

You might need direct access to native project files for specialized platform features, custom native code, or configuration requirements.

## Simple React Native Example

```jsx
import { View, Text, StyleSheet } from 'react-native';

export default function App() {
  return (
    <View style={styles.container}>
      <Text>Hello, React Native!</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center'
  }
});
```

## Key Takeaway

React Native provides the framework for mobile applications, while Expo simplifies the development process and access to mobile device features.

## Resources

- [React Native](https://reactnative.dev/)
- [Expo](https://expo.dev/)
- [Expo Snack](https://snack.expo.dev/)
- [Expo Development Workflow](https://docs.expo.dev/workflow/overview/)