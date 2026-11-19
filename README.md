# KidZ Zone for iPhone

A SwiftUI WKWebView shell (iOS 17+) around the live KidZ Zone web app, https://kidz-zone-mu.vercel.app.
Inside it the page switches to Apple's Human Interface Guidelines look from the shared Kolam iOS kit: large titles,
a Liquid Glass tab bar (Home, Learn, Play, Explore, Progress), back buttons with inline titles and haptics. The tab
bar hides while a game runs. The Android app uses Material 3 instead and the website keeps its Kolam look.

Generated from `kolam-design-system/ios/shell-template/new-shell.sh` (bundle id `com.gopinath.kidzzone`).

```sh
xcodebuild -project KidZZone.xcodeproj -scheme KidZZone -destination 'platform=iOS Simulator,name=iPhone 17 Pro' \
  -derivedDataPath build CODE_SIGNING_ALLOWED=NO build
xcrun simctl boot 'iPhone 17 Pro'; xcrun simctl install booted build/Build/Products/Debug-iphonesimulator/KidZZone.app
xcrun simctl launch booted com.gopinath.kidzzone
```

Debug builds accept `-KolamStartURL "<url>"` (open another route) and `-KolamJS "<line>"` (run one line of
JavaScript after the first load) on `simctl launch`, for screenshots. Simulator screenshots are in `screenshots/`.
Installing on other people's iPhones needs TestFlight or the App Store (Apple Developer Program).
