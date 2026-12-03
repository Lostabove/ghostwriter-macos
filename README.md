# Ghostwriter 26.08.3 macOS packaging backup

This backup preserves the edits used for a local Apple Silicon build of KDE Ghostwriter. The three patches came from the local files on December 3, 2026.

| Patch | Base | Changes |
| --- | --- | --- |
| `patches/ghostwriter-26.08.3.patch` | Ghostwriter 26.08.3 release tarball, tag `v26.08.3` at `ffadbed5a6bed4a6f9fa5baa96901b815ea7619f` | Disable CMake's bundle default for vendored cmark-gfm, re-enable it for Ghostwriter, embed the existing icon in the target's directory scope, and put the XML declaration first in the plist template. |
| `patches/craft-loader-path.patch` | KDE Craft `47999a5b056574891bbab42e2ae9bdcc96693cea` | Compute framework paths relative to the Mach-O file that loads them, including nested helpers and frameworks. |
| `patches/craft-blueprint.patch` | craft-blueprints-kde `12c0494543cd042202414416ca20e9a026f7fadc` | Add Ghostwriter and its build and runtime dependencies. `ghostwriter.py` is a standalone copy of the same recipe. |

The developer checkout was clean. The Ghostwriter source patch came from the unpacked Craft work tree, compared against the cached release archive. ECM's generated `.clang-format` was omitted. The source patch passed an application check against the unpacked archive. Both Craft patches passed reverse-application checks against the edited trees.

## Rebuild

Use an Apple Silicon Mac with Xcode command-line tools and a configured KDE Craft installation. The preserved build used arm64, a macOS 13.3 deployment target, RelWithDebInfo, Qt 6.12.0, and KDE Frameworks 6.32.0 components. Craft dependency versions can drift with blueprint updates. A clean rebuild and clean-machine launch remain to be verified.

Set `BACKUP` to the absolute path to this repository. Apply the patches to clean trees at the bases listed above. The Ghostwriter patch is applied manually after Craft unpacks the source.

```sh
CRAFT_ROOT="$HOME/CraftRoot"
PACKAGE=kde/applications/ghostwriter
BLUEPRINTS="$CRAFT_ROOT/etc/blueprints/locations/craft-blueprints-kde"

git -C "$CRAFT_ROOT/craft" apply "$BACKUP/patches/craft-loader-path.patch"
git -C "$BLUEPRINTS" apply "$BACKUP/patches/craft-blueprint.patch"
source "$CRAFT_ROOT/craft/craftenv.sh"
craft --target 26.08.3 --fetch --unpack "$PACKAGE"

SOURCE="$CRAFT_ROOT/build/$PACKAGE/work/ghostwriter-26.08.3"
(cd "$SOURCE" && git apply "$BACKUP/patches/ghostwriter-26.08.3.patch")

craft --target 26.08.3 --compile --install --qmerge --package "$PACKAGE"
```

Inspect the resulting DMG under `CraftRoot/tmp`. See [build evidence](EVIDENCE.md) for checks on the preserved build. The backup contains source patches and text. Distribution of the app and DMG is deferred pending a licensing review.

## Related upstream work

[KDE Ghostwriter merge request !61](https://invent.kde.org/office/ghostwriter/-/merge_requests/61/diffs) adds a bundle install destination in cmark-gfm and a macOS build guide using Homebrew, manually built KDE Frameworks, and macdeployqt. Both efforts address the cmark-gfm bundle configuration problem. This backup disables bundle creation for cmark-gfm in Ghostwriter's top-level CMake configuration. It also preserves plist and icon edits, a Craft recipe, and loader-relative dependency relocation in Craft. Those changes are outside the two files changed in !61.
