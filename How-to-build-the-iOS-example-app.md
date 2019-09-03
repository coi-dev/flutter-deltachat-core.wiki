## Clone flutter-deltachat-core Plugin

In order to build and test the example app you should do some steps beforehand. Open your Terminal and execute the following commands step by step:

```
git clone git@github.com:open-xchange/flutter-deltachat-core.git
cd flutter-deltachat-core

// Note: This step is just needed during the research process and
// should be deleted after merging branch 'OT-243' into 'develop'.
git checkout OT-243

git submodule update --init --recursive

flutter packages get
cd example/ios && pod install
```

## Configure Xcode

Open `example/ios/Runner.xcworkspace` with Xcode. In project navigator select the `Pods` project and then its `delta_chat_core` target.
