# `QmlTui.PtyView`

Embedded Unix pseudo-terminal (PTY) viewport for [QmlTui](https://github.com/qmltui/qmltui) backed by POSIX `openpty` and [`libvterm`](https://www.leonerd.org.uk/code/libvterm/). Supported on **Linux** and **macOS**.

![QmlTui.PtyView Example](docs/assets/casts/hello_ptyview.gif)

For a full-featured showcase using `QmlTui.PtyView`, see [`file_manager`](https://github.com/qmltui/apps/tree/main/apps/file_manager) in [`qmltui/apps`](https://github.com/qmltui/apps).

## Documentation

- **[Overview & Quickstart](docs/index.md)** ([Online Portal](https://qmltui.github.io/addons/ptyview/))
- **[Usage Guide](docs/guide.md)**: Process configuration, key interception, focus escape, scrollback, OSC security defaults, and `Runner` testing.
- **[API Reference](docs/reference.md)**: QML and C++ properties, signals, methods, and `ProcessState` enumeration.

## Consuming via CMake `FetchContent`

```cmake
include(FetchContent)
FetchContent_Declare(
    qmltui_ptyview
    GIT_REPOSITORY https://github.com/qmltui/ptyview.git
    GIT_TAG main
    GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(qmltui_ptyview)

qt_add_qml_module(my_app
    URI MyApp
    QML_FILES Main.qml
    DEPENDENCIES TARGET QmlTui::Core TARGET QmlTuiPtyView
)
target_link_libraries(my_app PRIVATE QmlTui::Core QmlTui::PtyView)
```

Pass `-DQMLTUI_PTYVIEW_USE_SYSTEM_LIBVTERM=ON` to consume a system-installed `libvterm` (`vterm >= 0.3` via `pkg-config`) instead of fetching the pinned `libvterm` 0.3.3 tarball via `FetchContent`, or link an installed package with `find_package(QmlTuiPtyView 0.6 REQUIRED)`.

## Standalone Build & Tests

```sh
cmake -S . -B build -DFETCHCONTENT_SOURCE_DIR_QMLTUI=/path/to/qmltui
cmake --build build
ctest --test-dir build -LE Demo --output-on-failure
./build/examples/hello_ptyview/ptyview_hello
```

To build against an installed `QmlTui` prefix and optionally install `QmlTui.PtyView` (`QmlTuiPtyViewConfig.cmake`):

```sh
cmake -S . -B build -DQMLTUI_USE_INSTALLED=ON -DCMAKE_PREFIX_PATH=/path/to/qmltui-prefix
cmake --build build
ctest --test-dir build -LE Demo --output-on-failure
cmake --install build --prefix /path/to/qmltui-prefix
```

## License

Source and build files are **BSD-3-Clause**; documentation is **CC-BY-4.0**. See [`LICENSE.md`](LICENSE.md) and [`THIRD-PARTY.md`](THIRD-PARTY.md).
