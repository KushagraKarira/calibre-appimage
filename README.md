# Calibre AppImage

Unofficial automated AppImage builds of [Calibre](https://calibre-ebook.com/) for Linux (`x86_64`). Download the latest build from the [Releases](https://github.com/KushagraKarira/calibre-appimage/releases/latest) page.

I just hate KDE dependencies in my gnome system and this is the only way to get books onto kindle.

## Usage

```bash
chmod +x Calibre-*-x86_64.AppImage
sha256sum -c Calibre-*-x86_64.AppImage.sha256
./Calibre-*-x86_64.AppImage
```

Bundled CLI/helper tools can also be invoked by passing the tool name (e.g., `./Calibre-*-x86_64.AppImage ebook-viewer`) or via a symlink named after the tool (`calibre`, `ebook-viewer`, `ebook-edit`, `lrfviewer`, `ebook-convert`, `calibredb`, `calibre-server`, `calibre-debug`).

> **Note:** These builds use the static AppImage `type2-runtime`, so `libfuse2` is not required. If FUSE mounting is unavailable (for example in containers, without `/dev/fuse`, or without `fusermount`/`fusermount3`), run with `--appimage-extract-and-run` (or extract once with `--appimage-extract` and run `./squashfs-root/AppRun`).

## PSA - from Kushagra Karira
The repo auto scans for releases in upstream, compiles a appimage and does a release.
Security check is done by Gemini since i couldn't follow best practices from StackOverflow.

## Donate
monero:46MxGabGzrQ721TmHf363aP2HHgYLMhL3GerzHcwb3fMGFAZM8Ft61vF4UK7Jzz56Jho6NJbt759nHKrWvDWM6J3HLZp9sG
