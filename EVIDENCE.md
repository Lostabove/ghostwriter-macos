# Local build evidence

Inspected the app on the latest local mount of `ghostwriter-26.08.3-macos-clang-arm64.dmg` on December 3, 2026.

- `file` identified the Ghostwriter executable as Mach-O 64-bit arm64.
- `plutil -lint` accepted the app's `Info.plist`.
- The plist's `CFBundleIconFile` resolves to `ghostwriter.icns`, present under `Contents/Resources` and 113,444 bytes.
- `otool -L` showed Ghostwriter loading Qt WebEngine through `@loader_path/../Frameworks/QtWebEngineWidgets.framework/Versions/A/QtWebEngineWidgets`.
- The nested QtWebEngineProcess helper used `@loader_path/../../../../QtWebEngineCore` and `@loader_path/../../../../../../../QtQuick.framework/Versions/A/QtQuick`. The relative path depends on the requesting Mach-O file's position in the bundle.
- The earlier build session reported live preview and spellchecking working locally. This backup inspection verified the mounted bundle and its metadata. GUI behavior and a clean-machine launch were not retested.

| Local artifact | SHA-256 |
| --- | --- |
| `ghostwriter-26.08.3.tar.xz` | `cbe3942aa77c3be2ba69de7d84702558d3776495673040f95b99c3cb3387240b` |
| `ghostwriter-26.08.3-macos-clang-arm64.dmg` | `f0a85ec45062308d6455fe25f414314dc61d522f79a3cd2a85847501648d06ca` |
