**Light Matter** is an HDR image and photo viewer for Windows and Linux. It features a simple and intuitive UI, photo browser with customisable locations, support for both High Dynamic Range (HDR) and Standard Dynamic Range (SDR) images, wide colour gamut, and ICC profiles.

This Wiki focuses on technical details of the implementation and how you can contribute to the project if you desire so.

## Tech stack

**Light Matter** is an [Electron](https://www.electronjs.org) application built with [Angular](https://angular.dev) UI. It is structured as an [NX monorepo](https://nx.dev).

Important 3rd party libraries:

- [wasm-vips](https://github.com/kleisauke/wasm-vips) is used to process images.
- [ExifTool](https://exiftool.org) (wrapped in [exiftool-vendored.js](https://github.com/photostructure/exiftool-vendored.js)) is used to read EXIF tags.
- [Jest](https://jestjs.io) is used to run unit-tests.
- [ESlint](https://eslint.org) is used for statical code analysis.
- [Storybook](https://storybook.js.org) is used for UI component maintenance.
- [dprint](https://dprint.dev) is used for code formatting.
- [Husky](https://typicode.github.io/husky/) manages git hooks.
- [Fluent UI System Icons](https://github.com/microsoft/fluentui-system-icons) is an icon set used throughout the application.
- [Junie](https://www.jetbrains.com/junie/) is sometimes used as an AI aid.

## Workspace structure

Read [[Workspace structure]] page to understand how the workspace is structured and which responsibilities each project has, 