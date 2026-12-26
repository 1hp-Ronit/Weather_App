# Weather_App

The compiled web build of a Flutter weather app: `index.html`, `main.dart.js`, the CanvasKit renderer and assets. The Dart source is not in this repository - what is here is the output of `flutter build web`.

Serve the folder over HTTP; opening `index.html` from disk will not work because the app loads its assets by path:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

To rebuild, run `flutter build web --release` in the source project and copy `build/web/` over this folder.
