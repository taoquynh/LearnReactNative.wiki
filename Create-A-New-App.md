## Tạo ứng dụng

- Tạo ứng dụng trong terminal:
```
npx react-native init AwesomeProject
```

- Tạo ứng dụng với phiên bản cụ thể:
```
npx react-native init AwesomeProject --version X.XX.X
```

- Tạo ứng dụng với template cụ thể:
```
npx react-native init AwesomeTSProject --template react-native-template-typescript
```
> Khi tạo ứng dụng, trên macOS, có thể sẽ gặp lỗi:
>```
>Failed to install CocoaPods dependencies for iOS project, which is required by this template.
>```
> Cách fix như sau:
>```
>sudo xcode-select --switch /Applications/Xcode.app
>```

## Chạy ứng dụng:
```
cd AwesomeProject
npx react-native start
```

- Nếu chạy với iOS:
```
npx react-native run-ios
```

- Nếu chạy với android:
```
npx react-native run-android
```

