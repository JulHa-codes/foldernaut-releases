# Foldernaut

**Your files. On course.**

Foldernaut is a native dual-pane file manager for macOS, built with SwiftUI. No web views, light and dark appearance, German and English user interface.

This repository only hosts the public releases of Foldernaut and the update feed used by the app. The source code is not public.

## Download

<!-- download:start -->
**[Download Foldernaut 1.0.0](https://github.com/JulHa-codes/foldernaut-releases/releases/download/v1.0.0/Foldernaut-1.0.0.dmg)** · macOS 14.0 or later · 6.7 MB

SHA-256: `33d72b5492ee29f10bd784be7d35e5ef350e9caa78397d596e68b8f65f73ab1a`
<!-- download:end -->

All published versions are in [`downloads`](downloads). Every release is signed with a Developer ID certificate and notarized by Apple.

## Installation

1. Open the downloaded `.dmg` file.
2. Drag **Foldernaut** onto the **Applications** folder.
3. Start Foldernaut from Launchpad or the Applications folder.

To update manually, quit Foldernaut and replace the copy in Applications. Settings, tabs and favorites are kept.

## Requirements

- macOS 14 Sonoma or later
- Apple silicon or Intel Mac (universal binary)

## Features

- Two independent file panes with any number of tabs, list and icon view
- Favorites, folder tree and mounted volumes (including network shares and disk images) in the sidebar
- Copy and move with a visible progress bar, drag and drop between panes
- Batch rename with live preview, search and replace and regular expressions
- File search, folder comparison and disk usage analysis
- Built-in text editor and Git integration
- Customizable action bar, light and dark appearance, offline help in German and English

## Automatic updates

Foldernaut checks for updates automatically using [Sparkle](https://sparkle-project.org). You can also choose **Foldernaut → Check for Updates …**. The update feed is the `appcast.xml` attached to the [latest release](../../releases/latest); every update is verified with an EdDSA signature before it is installed.

## Support

Please report problems and suggestions as an [issue](../../issues) in this repository.

## License

Foldernaut is free to download and use. It is proprietary software; see [LICENSE](LICENSE) for the terms.

Copyright © 2026 Julian Hackh. All rights reserved.
