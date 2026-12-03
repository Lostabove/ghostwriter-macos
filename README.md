# Ghostwriter on macOS

I got Ghostwriter 26.08.3 running on my Apple Silicon Mac and packaged it as a DMG with KDE Craft. This repo is where I'm keeping the patches and the steps I used. I've checked the icon, plist, and library paths in the packaged app. I still need to try a clean build and test it on another Mac. See [build notes](EVIDENCE.md) for the checks and checksums.

## What I changed

- [Ghostwriter](patches/ghostwriter-26.08.3.patch) — keep cmark-gfm from building as an app bundle, fix the plist, and put the existing icon in Ghostwriter.app. Based on the 26.08.3 release tarball (tag `v26.08.3`, commit `ffadbed5a6bed4a6f9fa5baa96901b815ea7619f`).
- [Craft](patches/craft-loader-path.patch) — resolve bundled library paths relative to the file that loads them. This matters for the Qt WebEngine helper buried inside the app. Based on `47999a5b056574891bbab42e2ae9bdcc96693cea`.
- [Craft blueprints](patches/craft-blueprint.patch) — add the [Ghostwriter recipe](ghostwriter.py) and its dependencies. Based on `12c0494543cd042202414416ca20e9a026f7fadc`.

## Build it

You'll need Xcode command-line tools and a working KDE Craft setup. My build used arm64, a macOS 13.3 deployment target, RelWithDebInfo, Qt 6.12.0, and KDE Frameworks 6.32.0 components.

Start in this repo with Craft and its blueprints at the commits above. Apply the Ghostwriter patch after Craft unpacks the tarball.

```sh
BACKUP="$PWD"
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

The DMG goes in `CraftRoot/tmp`. I'm keeping the installer local until I've reviewed the bundled dependencies' licenses.

## KDE's macOS draft

Scott Pessetto hit the same cmark-gfm issue in [KDE MR !61](https://invent.kde.org/office/ghostwriter/-/merge_requests/61/diffs). His patch adds a bundle install destination, and his guide uses Homebrew and macdeployqt. I turned off bundle creation for cmark-gfm and used Craft to build the app and make the DMG.
