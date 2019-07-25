## React Native 
* lets you build mobile apps using JavaScript
* uses the same design as React
* `import React, {Component} from 'react';
import {Text, View} from 'react-native';

class HelloReactNative extends Component {
  render() {
    return (
      <View>
        <Text>
          If you like React, you'll also like React Native.
        </Text>
        <Text>
          Instead of 'div' and 'span', you'll use native components
          like 'View' and 'Text'.
        </Text>
      </View>
    );
  }
}`
* allows for Hot Reloading while building, which lets you build faster while avoiding recompiling
* combines with components written in swift, java, or objective-c
* simple hello world tutorial https://facebook.github.io/react-native/docs/tutorial