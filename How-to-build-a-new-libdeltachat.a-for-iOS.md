### Preparations

`libdeltachat.a` is based on and built from the [Delta Chat core](https://github.com/open-xchange/deltachat-core-rust/tree/coi-metadata). Sometimes you need to build your own version based on a specific branch or with your own additions.

To build your own version of `libdeltachat.a` you need to have installed the Rust toolchain. If it's missing first you have to install it by executing this command in your terminal:

```
curl https://sh.rustup.rs -sSf | sh
```

In terminal change the directory to `ios/Libraries/delta_chat_core/` relative to the `flutter-deltachat-core` plugin. Update the plugin by executing the command:

```
git pull
```

Leave the `delta_chat_core/` directory and execute the build script to build `libdeltachat.a`:

```
cd ../ && ./build_core.sh
```

This will execute the build script [`build_core.sh`](https://github.com/open-xchange/flutter-deltachat-core/blob/develop/ios/Libraries/build_core.sh). 