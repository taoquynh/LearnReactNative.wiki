## Ứng dụng Hello World
- Tạo file HelloWorld.js
- Edit file:
```
import React from 'react';
import { View, Text } from 'react-native';

function HelloWorldApp() {
    return (
        <View
        style={{
            flex: 1,
            alignItems: "center",
            justifyContent: "center",
            backgroundColor: "#ff0"
        }}>
            <Text 
            style = {{
                color: "#fff"
            }}>
                Tao Thuy Quynh
            </Text>
        </View>
    )
}

export default HelloWorldApp;
```
- Edit file index.js
```
import HelloWorldApp from './HelloWorld';
```
and
```
AppRegistry.registerComponent(appName, () => HelloWorldApp);
```