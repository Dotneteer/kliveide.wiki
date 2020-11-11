# Building Klive IDE

Klive IDE is a mono-repository that currently has two projects with their corresponding `package.json files` withing the `packages` folder:
- `klive-emu`: The Klive Emulator. This package is an Electron shell application that implements the emulator.
- `klive-vsext`: The VS Code Extension for Klive IDE. This package is an extension you can install in VS Code (version over 1.46.0).

There is a `package.json` file in the project's root folder, which uses `lerna` to handle the monorepo.

## Install the Development Environment

Execute these commands:

```
git clone https://github.com/Dotneteer/kliveide.git
npm run bootstrap
```

## Working with the Packages

> Note: I know, the current build method is not a sophisticated solution, but it works. If you have some improvement for it, which works on Windows, Mac, and Linux, please contribute and create a PR accordingly.

### `klive-emu`

When you work with the `klive-emu` package, you can open either the root project folder or the `packages/klive-emu` folder. These commands in the root `package.json` file are redirected to `packages/klive-emu`:
- `dev` (`npm run dev`): Builds the Klive Emulator in development mode. This command watches for file changes (except the WebAssembly files) and rebuilds the `klive-emu` package when a change occurs.
- `spbuild` (`npm run spbuild`): Builds the WebAssembly part of the emulator.
- `start` (`npm start`): Starts the Klive Emulator

This is the method I use while developing the emulator:

1. I open a new terminal pane in VS Code and execute `npm run dev`.
2. In an additional terminal pane I execute `npm start`. Of course, I have to wait while the `npm run dev` command reaches the point when the initial compilation is done befor I can carry out `npm start`.
3. As I change the source code of the emulator, the first process watches for changes and continuously recreates the executable package. Of course, when I want to try the changes, I have to terminate the second process and then execute `npm start` again.
4. When I modify the WebAssembly code, I have to terminate the `npm run dev` process, too, as it does not watch for WebAssembly files.

If you do not like the two-terminal model, these are the commands to execute after every source code change to run the newest version:

```
npm run build:emu
npm start
```

The `npm run build:emu` command rebuilds the entire emulator (including the WebAssembly parts).
