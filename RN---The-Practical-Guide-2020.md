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