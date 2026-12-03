# macOS `.app` bundling

Run:

```sh
APP="OrbitalX.app"

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(sysctl -n hw.ncpu)

mkdir -p "$APP/Contents/MacOS"
mkdir -p "$APP/Contents/Resources"
mkdir -p "$APP/Contents/Frameworks"

cp build/OrbitalX "$APP/Contents/MacOS/OrbitalX"
cp -R assets "$APP/Contents/Resources/"
cp imgui.ini "$APP/Contents/Resources/imgui.ini"

# Bundle GLFW
GLFW_LIB="$(find "$(brew --prefix glfw)/lib" -maxdepth 1 -name 'libglfw*.dylib' -print -quit)"
GLFW_NAME="$(basename "$GLFW_LIB")"

cp -L "$GLFW_LIB" "$APP/Contents/Frameworks/$GLFW_NAME"

# Update GLFW dynamic library reference
GLFW_DEP="$(otool -L "$APP/Contents/MacOS/OrbitalX" | awk '/libglfw.*dylib/{print $1; exit}')"

install_name_tool -change "$GLFW_DEP" \
    "@executable_path/../Frameworks/$GLFW_NAME" \
    "$APP/Contents/MacOS/OrbitalX"

# Sign application
codesign --force --deep --sign - "$APP"
```

Create `OrbitalX.app/Contents/Info.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
"http://www.apple.com/DTDs/PropertyList-1.0.dtd">

<plist version="1.0">
<dict>
    <key>CFBundleExecutable</key>
    <string>OrbitalX</string>

    <key>CFBundleIdentifier</key>
    <string>com.orbitalx.app</string>

    <key>CFBundleName</key>
    <string>OrbitalX</string>

    <key>CFBundlePackageType</key>
    <string>APPL</string>

    <key>CFBundleVersion</key>
    <string>1.0</string>

    <key>CFBundleShortVersionString</key>
    <string>1.0</string>

    <key>LSMinimumSystemVersion</key>
    <string>13.0</string>

    <key>NSHighResolutionCapable</key>
    <true/>
</dict>
</plist>
```

You now have an app.

```sh
open OrbitalX.app
```
