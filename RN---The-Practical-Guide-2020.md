# Table of Content
* [Section 1](https://github.com/kitiya/rn-magic-number/wiki/Udemy-Tutorial#section-1-getting-started): Getting Started
* [Section 2](https://github.com/kitiya/rn-magic-number/wiki/Udemy-Tutorial#section-2-diving-into-the-basics): Diving into the Basics
* [Section 3](https://github.com/kitiya/rn-magic-number/wiki/Udemy-Tutorial#section-3-debugging-react-native-apps): Debugging React Native Apps
* [Section 4](https://github.com/kitiya/rn-magic-number/wiki/Udemy-Tutorial#section-4-components-styling-layouts---building-a-guess-a-number-app): Components, Styling, Layouts - Building a guess a number app
* [Section 5](https://github.com/kitiya/rn-magic-number/wiki/Udemy-Tutorial#section-5-responsive--adaptive-user-interface-and-apps): Responsive & Adaptive User Interface and Apps

# Section 1: Getting Started

# Section 2: Diving into the Basics

# Section 3: Debugging React Native Apps

# Section 4: Components, Styling, Layouts - Building a guess a number app
### 83. ScrollView & Flexbox
* Using **`contentContainerStyle`** to style the `<ScrollView />` or `<FlatList />`
* Using **`flexGrow: 1`** in the <ScrollView /> to take up as much space in the same way as `flex: 1`. However, `flexGrow` is more flexible that it will reserve properties we have in the `<ScrollView />` component.

### 84. Using `FlatList` instead of `ScrollView`
* **REVIEW NEEDED*****

### 85. Section Summary
![Core Component & Styling Summary](https://i.imgur.com/UwOc1bV.png)

# Section 5: Responsive & Adaptive User Interface and Apps
### 90. Introducing the Dimensions API
You can get the application window's width and height using the following code:

```js
import { Dimensions } from 'react-native';

const windowWidth = Dimensions.get('window').width;
const windowHeight = Dimensions.get('window').height;
```

### 91. Using Dimensions in `if` checks
```js
// approach #1: inside styles
width: Dimensions.get("window").width > 500 ? "60%" : "80%",

// approach #2: inside a JSX component
<Card style={Dimensions.get('window').height > 600 ? styles.container : styles.containerSmall} />

// approach #3: inside JS code
if (Dimensions.get('window').height > 600) {
  return <View>{ // content }</View>
}
return <View>{ // small content }</View>
```

### 92. Calculating Sizes Dynamically

```js
// Set top margin to 3% of the device's height
marginTop: Dimensions.get("window").height * 0.03
```

### 93. Problems with Default Device Orientations
Changing the "**orientation**" config in the `app.json` file
* `"portrait"`: portrait view only
* `"default"`: allows both portrait and landscape views.

```json
"expo": {
  "orientation": "portrait",
  "orientation": "default",
}
```

### 94. Controlling Orientation & Using the KeyboardAvoidingView
[`KeyboardAvoidingView`](https://docs.expo.io/versions/latest/react-native/keyboardavoidingview/) is a component to solve the common problem of views that need to move out of the way of the virtual keyboard. It can automatically adjust either its height, position, or bottom padding based on the position of the keyboard.

Example usage:
```js
import { KeyboardAvoidingView } from 'react-native';

// iOS works well with behavior='position'
<KeyboardAvoidingView behavior="position" keyboardVerticalOffset={0}>
  //... your UI ...
</KeyboardAvoidingView>

// Android works well with behavior='padding'
<KeyboardAvoidingView style={styles.container} behavior="padding" enabled>
  //... your UI ...
</KeyboardAvoidingView>
```

### 95. Listening to Orientation Changes
When using `Dimensions.get("window").width` in the `StyleSheet` below, the device's dimensions are calculated only when the app starts and doesn't adjust when our screen size changes i.e. from portrait to landscape view.

```js
const styles = StyleSheet.create({
  button: {
    // this code only runs once in our app lifecycle
    width: Dimensions.get("window").width / 4,
  },
  
});
```

To keep track of device orientation dynamically, we need to use `useState` and `useEffect` in our javascript code.

```js
  const [buttonWidth, setButtonWidth] = useState(
    Dimensions.get("window").width / 4
  );

  // executed everytime the screen's orientation changes
  useEffect(() => {
    const updateLayout = () => {
      setButtonWidth(Dimensions.get("window").width / 4);
    };

    Dimensions.addEventListener("change", updateLayout);

    return () => {
      Dimensions.removeEventListener("change", updateLayout);
    };
  });

  <View style={ width: buttonWidth }>
    // <Button />
  </View>

```

### 99. Expo's `ScreenOrientation` API
[`ScreenOrientation`](https://docs.expo.io/versions/latest/sdk/screen-orientation/) from `expo` allows changing supported screen orientations at runtime, and subscribing to orientation changes. This will take priority over the `orientation` key in `app.json`.

#### Installation
```
expo install expo-screen-orientation
```

#### Example
```js
import * as ScreenOrientation from "expo-screen-orientation";

// example #1: from the magic number project
ScreenOrientation.lockAsync(ScreenOrientation.OrientationLock.PORTRAIT);

// example #2: from the documentation
async function changeScreenOrientation() {
  await ScreenOrientation.lockAsync(ScreenOrientation.OrientationLock.LANDSCAPE_LEFT);
}
```

### 100. Introducing the [Platform API](https://docs.expo.io/versions/latest/react-native/platform-specific-code/)
React Native provides two ways to organize your code and separate it by platform:
1. Using the Platform module.
1. Using platform-specific file extensions.

#### Platform Module
React Native provides a module that detects the platform in which the app is running. You can use the detection logic to implement platform-specific code. Use this option when only small parts of a component are platform-specific.

```js
import { Platform, StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  height: Platform.OS === 'ios' ? 200 : 100,
  backgroundColor: Platform.OS === 'android' ? 'red' : 'blue',
});
```