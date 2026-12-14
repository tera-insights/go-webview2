# Tera Insights' fork of go-webview2

Branch `ticrypt-v1.0.22` is github.com/wailsapp/go-webview2 v1.0.22, the release that Wails 2
pins, with one change: `Chromium.Focus` (pkg/edge/chromium.go) logs a refused focus instead of
exiting the process, and does nothing until the controller is ready. Upstream made that change
only in the Wails 3 webview2 module (wailsapp/wails#5568 and #5658); no go-webview2 release has
it.

It is used through a `replace`, so the module path in go.mod stays github.com/wailsapp/go-webview2:

    replace github.com/wailsapp/go-webview2 => github.com/tera-insights/go-webview2 v1.0.22-ticrypt.1

Drop the `replace` when Wails 2 moves to a go-webview2 release whose Focus no longer exits.

The original README follows.

---


This is a locally maintained fork of [go-webview2](https://github.com/jchv/go-webview2) 
that is intended to be used with Wails applications. It is not intended to be used
as a standalone package.

----------------

To update this package, run the following commands:

```bash
task update
```

----------------

Original README.md follows:

# go-webview2

This is a proof of concept for embedding Webview2 into Go without CGo. It is based
on [webview/webview](https://github.com/webview/webview) and provides a compatible API.

## Notice

Because this version doesn't currently have an EdgeHTML fallback, it will not work unless you have a Webview2 runtime
installed. In addition, it requires the Webview2Loader DLL in order to function. Adding an EdgeHTML fallback should be
technically possible but will likely require much worse hacks since the API is not strictly COM to my knowledge.

## Demo

For now, you'll need to install the Webview2 runtime, as it does not ship with Windows.

[WebView2 runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)

After that, you should be able to run go-webview2 directly:

```
go run go-webview2/cmd/demo
```

This will use go-winloader to load an embedded copy of WebView2Loader.dll.

If this does not work, please try running from a directory that has an appropriate copy of `WebView2Loader.dll` for your
GOARCH. If _that_ worked, *please* file a bug so we can figure out what's wrong with go-winloader :)
