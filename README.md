# PopClip Extension for Mac App Index

A lightweight PopClip extension that searches selected text on [Mac App Index](https://macappindex.com) to find native macOS apps, comparisons, and alternatives.

## Install

### Option 1: Download the packaged release

1. Download `SearchMacAppIndex.popclipextz` from the [latest GitHub Release](https://github.com/nyyhao/popclip-macappindex/releases/latest).
2. Double-click `SearchMacAppIndex.popclipextz` to install it in PopClip.

### Option 2: Install as a PopClip snippet

Select the YAML block below and choose **Install "Search Mac App Index"** from the PopClip bar:

```yaml
#popclip
name: Search Mac App Index
identifier: com.macappindex.popclip.extension.search
description: Search selected text on Mac App Index to find native macOS apps and alternatives.
icon: symbol:magnifyingglass
url: https://macappindex.com/apps?q=***
cleanQuery: true
```

## Usage

Highlight any Mac app name (for example `Raycast` or `Rectangle`) or category keyword anywhere on macOS, then click the magnifying glass icon in PopClip. Your browser opens directly to the matching search results on [Mac App Index](https://macappindex.com).

## Privacy

This extension uses a declarative PopClip Open URL action with no shell scripts or background network calls. Selected text is only passed as a `q` query parameter to `https://macappindex.com/apps` when you click the action.

## License

MIT License. See [LICENSE](LICENSE) for details.
