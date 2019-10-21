## Preparations

`libdeltachat.a` is based on and built from the [Delta Chat Core](https://github.com/open-xchange/deltachat-core-rust/tree/coi-metadata). Sometimes you need to build your own version based on a specific branch or with your own additions.

To build your own version of `libdeltachat.a` you should have installed the Rust toolchain before. You can check if it's installed by simply execute the command:

```
rustc --version
```

If you see something like this:

```
$ ~ rustc --version
rustc 1.36.0 (a53f9df32 2019-07-03)
```

there is nothing more to do regarding Rust. Otherwise, if it's missing, execute this command in your terminal:

```
curl https://sh.rustup.rs -sSf | sh
```

In terminal change the directory to `ios/Libraries/delta_chat_core/` relative to the `flutter-deltachat-core` plugin path. Update the plugin by executing the command:

```
git pull
```

## Build Delta Chat Core Library
Leave the `delta_chat_core/` directory and execute the build script to create `libdeltachat.a`:

```
cd ../ && ./build_core.sh
```

Now the shell script [`build_core.sh`](https://github.com/open-xchange/flutter-deltachat-core/blob/develop/ios/Libraries/build_core.sh) is excuted. So, this will take a while. You can standup to have a break, walk into the kitchen to grab a _coffee|tea|glas of water|~~Whiskey~~Lemon Soda|Whatever_, or you browse to [Cancer Research Institute](https://www.cancerresearch.org/join-the-cause/donate) to donate for cancer research.

If the build script is done and everything is fine, then you should read something like that in your terminal:

```
🎉🚀🤘🏻 Hooray... build and installation of Deltachat-Core successfully finished! 👏
```

That's all building `libdeltachat.a`. The library is placed in the same directory as the build script `build_core.sh` is. Leave it there, open Xcode and proceed with [configure Xcode to use the Delta Chat Core](https://github.com/open-xchange/flutter-deltachat-core/wiki/How-to-build-the-iOS-example-app).