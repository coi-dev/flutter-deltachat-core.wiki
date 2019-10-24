![stability-wip](https://img.shields.io/badge/WIP-work_in_progress-lightgrey.svg)

## Clone flutter-deltachat-core Plugin

In order to build and test the example app you should do some steps beforehand. Open your Terminal and execute the following commands step by step:

```
git clone git@github.com:open-xchange/flutter-deltachat-core.git
cd flutter-deltachat-core

git submodule update --init --recursive

flutter packages get
cd example/ios && pod install
```

Now you're done. 🎉  
You should be able to build and run the example application.