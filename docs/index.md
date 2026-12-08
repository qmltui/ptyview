# `QmlTui.PtyView`

Embedded Unix pseudo-terminal (PTY) viewport for [QmlTui](https://github.com/qmltui/qmltui) backed by POSIX `openpty` and [`libvterm`](https://www.leonerd.org.uk/code/libvterm/). Supported on **Linux** and **macOS**.

![QmlTui.PtyView Example](assets/casts/hello_ptyview.gif)

For a full-featured showcase using `QmlTui.PtyView`, see [`file_manager`](https://github.com/qmltui/apps/tree/main/apps/file_manager) in [`qmltui/apps`](https://github.com/qmltui/apps).

## Documentation

- **[Usage Guide](guide.md)**: Process configuration, key interception, focus escape, `sendText()`, scrollback, OSC security defaults, and `Runner` testing.
- **[API Reference](reference.md)**: QML and C++ properties, signals, methods, `ProcessState` enumeration, and C++ usage.

## Provided Types (`import QmlTui.PtyView`)

| Type | Kind | Summary |
| :--- | :--- | :--- |
| `PtyView` | C++ `qmltui::Item` | Hosts an interactive child process inside a Unix PTY (`openpty` + `libvterm`), rendering cells, colors, scrollback, and a vertical scrollbar while forwarding keyboard, paste, and SGR mouse events. |

## Quick Usage

```qml
pragma ComponentBehavior: Bound

import QtQml
import QmlTui
import QmlTui.PtyView

Terminal {
    id: root

    PtyView {
        id: pty
        anchors.fill: parent
        focus: true
        program: defaultUserShell()
        arguments: ["-l"]
        autoStart: true

        Keys.priority: Keys.BeforeItem
        Keys.onPressed: event => {
            if ((event.modifiers & Qt.ControlModifier) && event.key === Qt.Key_Q) {
                pty.terminate();
                Qt.quit();
                event.accepted = true;
            }
        }

        onFinished: exitCode => Qt.quit()
    }
}
```

See [`examples/hello_ptyview/`](../examples/hello_ptyview/) for a complete runnable demo.

## Consuming in CMake

### Option 1: CMake `FetchContent`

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

Pass `-DQMLTUI_PTYVIEW_USE_SYSTEM_LIBVTERM=ON` to consume a system-installed `libvterm` (`vterm >= 0.3` via `pkg-config`) instead of fetching the pinned `libvterm` 0.3.3 tarball via `FetchContent`.

### Option 2: Installed Package (`find_package`)

```cmake
find_package(QmlTui 0.6 REQUIRED COMPONENTS Core)
find_package(QmlTuiPtyView 0.6 REQUIRED)
target_link_libraries(my_app PRIVATE QmlTui::Core QmlTui::PtyView)
```

## Standalone Build & Tests

```sh
cmake -S . -B build -DFETCHCONTENT_SOURCE_DIR_QMLTUI=/path/to/qmltui
cmake --build build
ctest --test-dir build -LE Demo --output-on-failure
./build/examples/hello_ptyview/ptyview_hello
```

To build against an installed `QmlTui` prefix and install `QmlTui.PtyView` (`QmlTuiPtyViewConfig.cmake`):

```sh
cmake -S . -B build -DQMLTUI_USE_INSTALLED=ON -DCMAKE_PREFIX_PATH=/path/to/qmltui-prefix
cmake --build build
ctest --test-dir build -LE Demo --output-on-failure
cmake --install build --prefix /path/to/qmltui-prefix
```

## Security Defaults

- `PtyView` launches `program` and `arguments` directly via `QProcess::start()` without shell interpolation. It only falls back to `QProcess::splitCommand(program)` when `arguments` is empty and `program` is not an existing executable path—pass explicit `arguments` and never pass untrusted strings in `program`.
- OSC 52 clipboard writes (`allowClipboardWrite`) and OSC 9 / 777 notifications (`allowNotifications`) are disabled by default and opt-in via signals. See the [Usage Guide](guide.md#security-defaults-and-osc-permissions).

## License

Source and build files are **BSD-3-Clause**; documentation is **CC-BY-4.0**. Upstream `libvterm` is MIT-licensed. See [`LICENSE.md`](../LICENSE.md) and [`THIRD-PARTY.md`](../THIRD-PARTY.md).
