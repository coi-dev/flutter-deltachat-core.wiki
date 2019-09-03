![stability-wip](https://img.shields.io/badge/WIP-work_in_progress-lightgrey.svg)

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

## Configure Example App in Xcode

In Terminal run:

```
open example/ios/Runner.xcworkspace
```

to open the Xcode workspace. In project navigator select the `Pods` project and then its `delta_chat_core` target.

![libdeltachat](https://user-images.githubusercontent.com/871198/64189902-820e9500-ce75-11e9-9d88-b37a0ffd50f2.jpg)

Drag the `libdeltachat.a` item from Project Navigator to `Linked Frameworks and Libraries`.

Open the `Build Settings` tab and search for `Library Search Paths`. Double click the entry and drag the `Classes` item from Project Navigator into the popup.

![libdeltachat2](https://user-images.githubusercontent.com/871198/64190399-969f5d00-ce76-11e9-8c7d-2a62d196b7f6.jpg)

Now you're done. 🎉  
You should be able to build and run the example application.