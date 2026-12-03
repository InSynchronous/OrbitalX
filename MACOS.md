# macOS `.app` bundling

Run:

```sh
APP="OrbitalX.app"

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(sysctl -n hw.ncpu)

mkdir -p "$APP/Contents/MacOS"
mkdir -p "$APP/Contents/Resources"

cp build/OrbitalX "$APP/Contents/MacOS/OrbitalX"
cp -R assets "$APP/Contents/Resources/"
cp imgui.ini "$APP/Contents/Resources/imgui.ini"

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
