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
open Runner.xcworkspace
```

to open the Xcode workspace. In project navigator select the `Pods` project and then its `delta_chat_core` target.

![libdeltachat](https://user-images.githubusercontent.com/871198/64361804-91c0e180-d00d-11e9-92c7-ab275c0e76cc.png)

Drag the `libdeltachat.a` item from Project Navigator to `Linked Frameworks and Libraries`.

Now you're done. 🎉  
You should be able to build and run the example application.